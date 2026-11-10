# Week 10 Lab: End-to-End Performance Investigation

## What you'll be able to do after this lab

- Measure your app's speed from the outside with k6, and read p50 and p95 instead of an average
- Use the USE method with Prometheus to see which resource is under pressure
- Find where a request's time actually goes: the client, the web pod, or the database
- Diagnose a query that returns too much, and a missing index, with `pg_stat_statements` and `EXPLAIN (ANALYZE, BUFFERS)`
- Recognize CPU throttling caused by a container's limit, and fix drift through OpenTofu
- Add a k6 threshold gate to GitHub Actions, and say what it can and cannot catch

Week 9 made sure you could get your data back. This week asks how fast the app serves it. Your app works, and "works" is not a number. You will give it a bit more data and watch the same code slow down. You will find out why with the tools from Weeks 6 to 9, and the answer is not where most people look first. Then a second problem arrives from the infrastructure side, and you will end by adding a check to your pipeline so the first problem cannot come back unnoticed.

---

## Quick Reference: Terms You'll See in This Lab

| Term | What it means |
| --- | --- |
| **End-to-end latency** | How long a user waits, from sending a request to receiving the whole response. It includes every layer in between. |
| **Percentile (p50, p95)** | p95 is the time that 95% of requests beat. p50 is the median. A few very slow requests barely move an average and show up clearly in p95. |
| **Throughput** | How many requests per second the app completes. |
| **k6** | A free load-testing tool. You write a script, and it sends requests from many pretend users and reports the timings. |
| **Virtual user (VU)** | One pretend user in a k6 test, repeating the script in a loop. |
| **Threshold** | A pass or fail rule in a k6 script, such as "p95 under 500 ms". If it is crossed, k6 exits with an error. |
| **USE method** | For every resource, check Utilization (how busy), Saturation (how much is waiting), and Errors. |
| **CPU limit and throttling** | A container's CPU limit is a ceiling. When it wants more, the kernel pauses it for the rest of each 100 ms slice. That pause is throttling. |
| **`pg_stat_statements`** | A Postgres extension that records every query shape, with how often it ran, how long it took, and how many rows it returned. |
| **`EXPLAIN (ANALYZE, BUFFERS)`** | Runs a query and reports the plan Postgres used, the time each step took, and how many pages it read. |
| **Sequential scan and index scan** | A sequential scan reads every row. An index scan jumps to the rows it needs. |
| **Drift** | When the live cluster no longer matches the files that describe it. |

---

## Before You Begin

Pick up where Week 9 left off. SSH or reconnect through VS Code, then confirm the stack and the delivery loop are running:

```
kubectl get pods
kubectl get pods --namespace monitoring
tail -n 3 ~/deploy.log
```

`web` and `db` should be `Running`, and so should the three Prometheus pods. The last lines of the log should say `up to date`. If you see `BLOCKED`, `SKIPPED` or `FAILED` lines, fix those first.

> **How to run the command blocks in this lab.** Paste each block into the terminal in VS Code, not into an editor tab or the New File box. Each line should run on its own and print its own output. Two things go wrong often:
>
> - A command prints a screen of help text, or an error that names the next command. Your lines were joined into one. Run them again one at a time.
> - A command keeps running until you press `Ctrl+C`, such as `tail -f`, `kubectl port-forward` or anything with `--watch`. Stop it with `Ctrl+C` before you run the next block, unless the lab tells you to leave it running.

Start from a clean repository:

```
cd ~/inet4031-<your-username>
git checkout master
git pull origin master
git status
```

`git status` should end with `nothing to commit, working tree clean`. If it lists modified files, stop and ask your TA/professor. The deploy loop skips every run while a tracked file is modified, and you will see `SKIPPED` in `~/deploy.log`.

Check that your pods carry the labels the earlier weeks expect, that the web image is in k3s, and that your disk has room:

```
kubectl get pods --show-labels
sudo k3s crictl images | grep week-4-web
df -h /
```

The `db` pod should show `app=db`, and the `web` pods `app=web`. If you see different labels, such as `io.kompose.service=db`, stop and tell your TA/professor. Your cluster does not match your OpenTofu files. The image list should show `week-4-web` with the tag `latest`. For `df`, look at the `Use%` column. Under 80% is fine. Over 80%, read **If Your VM Runs Out of Disk Space** near the end of this page before you go on, because this lab builds an image and adds data.

> **Everything in your cluster is managed by OpenTofu.** Since Week 5, anything that changes the cluster goes through a pull request and the pipeline. This lab breaks that rule once, on purpose and in a small way, in Part 7, so you can see what it costs. Do not do it anywhere else.

Create a new Google Doc for Week 10, same as previous weeks.

> **Discussion Q1:** When you say your app is "fast enough", what do you mean? Name one number that could settle the question, say who should get to choose it, and say what you would do if you could not get that person to answer.

---

## Part 1: Two Ideas, One Request

Think of one visit to your app as a request that passes through layers: the user's machine, the web pod, the database, and back. **End-to-end latency** is everything added together, and a user feels only the total. If you only watch one layer, you can spend a week speeding up the wrong one.

You will look at each layer with the tool that suits it:

| Layer | What to look at | Where you look |
| --- | --- | --- |
| The user | latency percentiles, throughput, failures | k6 |
| The web pod | CPU use, throttling, memory, restarts | Prometheus, through `pq.sh` |
| The database | which queries cost the most, how many rows they return, their plan | `pg_stat_statements` and `EXPLAIN` |
| The VM | how busy the CPU is, how much memory is free | Prometheus, through `pq.sh` |

For the resource layers, use the **USE method**. For each resource, ask three questions: how busy is it (utilization), is work queuing up behind it (saturation), and is it failing (errors)? A resource that is busy but never queues is fine. One that queues is the bottleneck.

Two cautions. Report **p95**, not the average: if most requests take 20 ms and a few take 3 seconds, the average looks healthy and your unluckiest users do not. And remember that k6 will run on your VM, next to the cluster it is testing. It shares the VM's CPU with everything else, including the deploy loop and any cron jobs from earlier weeks. Keep the load modest, and treat the numbers as a comparison between runs, not as absolute truth.

> **Discussion Q2:** A teammate says "our average response time is 80 ms, so we are fine." Give a concrete example of how that can be true while one user in twenty waits several seconds. Why is p95 a better number to put in a promise?

---

## Part 2: Get Your Tools Ready

This part installs k6, writes this week's scripts, turns on `pg_stat_statements` through the pipeline, and takes a baseline.

### Step 1: Install k6

k6 is a single program. The commands below download it for your VM's CPU type, check the download against a published checksum, and put it on your path. A checksum pinned in this page means a tampered download fails loudly, the same habit as pinning commit hashes in Week 6:

```
K6_VERSION=2.3.0
ARCH="$(dpkg --print-architecture)"
case "$ARCH" in
  amd64) K6_SHA=39c3117b6af817592dcd0ce4242105c0a7af10948c2a425306f0be8f7a8a8ab1 ;;
  arm64) K6_SHA=5ca3433e8201da72a284aaa241a1bb5fb47f4abb4e384d39410ddd8062f49b90 ;;
  *) echo "Unsupported CPU type: $ARCH" ;;
esac
curl -fsSL -o /tmp/k6.tgz "https://github.com/grafana/k6/releases/download/v${K6_VERSION}/k6-v${K6_VERSION}-linux-${ARCH}.tar.gz"
echo "${K6_SHA}  /tmp/k6.tgz" | sha256sum -c -
tar -xzf /tmp/k6.tgz -C /tmp
sudo install -m 0755 "/tmp/k6-v${K6_VERSION}-linux-${ARCH}/k6" /usr/local/bin/k6
rm -rf /tmp/k6.tgz "/tmp/k6-v${K6_VERSION}-linux-${ARCH}"
k6 version
```

The checksum line should print `/tmp/k6.tgz: OK`, and the last command should print `k6 v2.3.0`.

> **⚠️ If the checksum line says `FAILED`,** do not go on. The download is damaged or has been tampered with. Run the block again, and tell your TA/professor if it fails twice.

### Step 2: Write this week's scripts

Create a branch and the files. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b performance-tools
git branch --show-current
mkdir -p week-10
cat > week-10/sql.sh << 'EOF'
#!/usr/bin/env bash
# Run SQL in the database pod. With no argument, print the row count of every table.
# Usage: ./week-10/sql.sh                    (row counts)
#        ./week-10/sql.sh 'SELECT version()' (any one statement)

set -eu

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

if [ "$#" -gt 1 ]; then
  echo "Usage: $0 ['SQL statement']" >&2
  exit 2
fi

psql_in_pod() {
  kubectl exec -i deploy/db -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -v ON_ERROR_STOP=1 "$@"' sh "$@"
}

if [ "$#" -eq 1 ]; then
  printf '%s\n' "$1" | psql_in_pod
  exit 0
fi

# No argument: ask Postgres for the table names, then count the rows in each one.
counts="$(printf '%s\n' \
  "SELECT format('SELECT %L || '': '' || count(*) FROM %I.%I', relname, schemaname, relname) FROM pg_stat_user_tables ORDER BY relname \\gexec" \
  | psql_in_pod -tA)"

if [ -z "$counts" ]; then
  echo "(no tables)"
else
  echo "$counts"
fi
EOF
```

```
cat > week-10/run-k6.sh << 'EOF'
#!/usr/bin/env bash
# Run a k6 test against your web Service, save the result, and print a one-line summary.
# Usage: ./week-10/run-k6.sh <test-file> <label>
#   For example: ./week-10/run-k6.sh week-10/smoke-test.js baseline

set -eu

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

if [ "$#" -ne 2 ]; then
  echo "Usage: $0 <test-file> <label>" >&2
  exit 2
fi

TEST="$1"
LABEL="$2"
OUT="$HOME/.k6-$LABEL.json"

# The Service's own address spreads requests across every web pod, which a port-forward does not.
IP="$(kubectl get service web -o jsonpath='{.spec.clusterIP}')"
export BASE_URL="http://${IP}:8080"

status=0
k6 run --quiet --no-color --summary-export="$OUT" "$TEST" || status=$?

python3 - "$OUT" "$LABEL" <<'PY'
import json, sys
d = json.load(open(sys.argv[1]))["metrics"]
dur, reqs = d["http_req_duration"], d["http_reqs"]
kb = d["data_received"]["count"] / max(reqs["count"], 1) / 1024
print(f"{sys.argv[2]}: p50 {dur['med']:.0f} ms | p95 {dur['p(95)']:.0f} ms | {reqs['rate']:.1f} requests/s | "
      f"{d['http_req_failed']['value'] * 100:.1f}% failed | {kb:.0f} KB per response")
PY

if [ "$status" -eq 0 ]; then
  echo "Thresholds: all passed."
else
  echo "Thresholds: at least one FAILED (k6 exit code $status)."
fi
exit "$status"
EOF
```

```
cat > week-10/k6-stat.sh << 'EOF'
#!/usr/bin/env bash
# Print one number from a saved k6 run.
# Usage: ./week-10/k6-stat.sh <label> <p50|p95|rps>

set -eu

if [ "$#" -ne 2 ]; then
  echo "Usage: $0 <label> <p50|p95|rps>" >&2
  exit 2
fi

FILE="$HOME/.k6-$1.json"
if [ ! -f "$FILE" ]; then
  echo "There is no saved run called '$1' ($FILE)." >&2
  exit 1
fi

python3 - "$FILE" "$2" <<'PY'
import json, sys
d = json.load(open(sys.argv[1]))["metrics"]
pick = {
    "p50": lambda: f"{d['http_req_duration']['med']:.0f}",
    "p95": lambda: f"{d['http_req_duration']['p(95)']:.0f}",
    "rps": lambda: f"{d['http_reqs']['rate']:.1f}",
}
if sys.argv[2] not in pick:
    sys.exit("Pick one of: p50, p95, rps")
print(pick[sys.argv[2]]())
PY
EOF
```

```
cat > week-10/throttle.sh << 'EOF'
#!/usr/bin/env bash
# Ask Prometheus in what share of its CPU periods the web container was held back by its CPU limit.
# Needs the Prometheus port-forward from Week 6. Usage: ./week-10/throttle.sh <label>

set -eu

HERE="$(cd "$(dirname "$0")" && pwd)"

if [ "$#" -ne 1 ]; then
  echo "Usage: $0 <label>" >&2
  exit 2
fi

QUERY='sum(rate(container_cpu_cfs_throttled_periods_total{container="web"}[3m])) / sum(rate(container_cpu_cfs_periods_total{container="web"}[3m]))'
answer="$("$HERE/../week-6/pq.sh" "$QUERY")"
value="$(printf '%s\n' "$answer" | awk '/->/ {print $NF}' | head -n 1)"

if [ -z "$value" ]; then
  echo "Prometheus has no CPU-period data for the web container yet. Wait a minute and try again." >&2
  exit 1
fi

percent="$(python3 -c 'import math, sys
v = float(sys.argv[1])
print(0 if math.isnan(v) else round(v * 100))' "$value")"

echo "$percent" > "$HOME/.throttle-$1"
echo "$1: the web container was held back by its CPU limit in $percent% of its CPU periods"
EOF
```

```
cat > week-10/smoke-test.js << 'EOF'
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  vus: 3,
  duration: __ENV.DURATION || '1m',
  discardResponseBodies: true,
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get(`${BASE_URL}/`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(1);
}
EOF
```

```
cat > week-10/ramped-test.js << 'EOF'
import http from 'k6/http';
import { check, sleep } from 'k6';

const BASE_URL = __ENV.BASE_URL || 'http://localhost:8080';

export const options = {
  stages: [
    { duration: '30s', target: 5 },
    { duration: '1m', target: 20 },
    { duration: '30s', target: 0 },
  ],
  discardResponseBodies: true,
  thresholds: {
    http_req_duration: ['p(95)<500'],
    http_req_failed: ['rate<0.01'],
  },
};

export default function () {
  const res = http.get(`${BASE_URL}/`);
  check(res, { 'status is 200': (r) => r.status === 200 });
  sleep(0.5);
}
EOF
chmod +x week-10/sql.sh week-10/run-k6.sh week-10/k6-stat.sh week-10/throttle.sh
bash -n week-10/sql.sh
bash -n week-10/run-k6.sh
bash -n week-10/k6-stat.sh
bash -n week-10/throttle.sh
```

`git branch --show-current` should print `performance-tools`, and the `bash -n` lines should print nothing. What the files do:

- **`sql.sh`** runs SQL inside the `db` pod, the same helper as last week. With no argument it counts the rows in every table.
- **`smoke-test.js`** is a small, steady test: 3 virtual users, each asking for the home page once a second. Its two thresholds say that p95 must stay under 500 ms and fewer than 1% of requests may fail. `discardResponseBodies` makes k6 download the pages without keeping them, so the test does not eat the VM's memory.
- **`ramped-test.js`** raises the load in stages, from 5 up to 20 users, with a shorter pause between requests. You will use it to put real pressure on the web pod.
- **`run-k6.sh`** runs one of those tests against your `web` Service and saves the result under a label you choose. It aims at the Service's own address, because that spreads requests across every web pod. A port-forward would send everything to one.
- **`k6-stat.sh`** and **`throttle.sh`** read numbers back out later: a saved k6 result, and how often Prometheus says the web container was held back by its CPU limit.

### Step 3: Turn on `pg_stat_statements`

`pg_stat_statements` records every query shape, but Postgres only loads it when it starts, so it has to be switched on in the database container's startup arguments. That is a change to `db.tf`, and it goes through the pipeline like any other. This adds one line to the `db` container, after the `image` line, and `tofu fmt` lines up the spacing. It is safe to run twice:

```
grep -q 'shared_preload_libraries' week-5/db.tf || sed -i '/image = "postgres:16"/a\          args  = ["postgres", "-c", "shared_preload_libraries=pg_stat_statements"]' week-5/db.tf
cd week-5
tofu fmt
grep -c 'shared_preload_libraries' db.tf
tofu validate
tofu plan -no-color | grep -E '^ +# .* (will be|must be)|^Plan:'
cd ..
```

The `grep -c` should print `1`, and `tofu validate` should print `Success!`. The plan should print exactly two lines:

```
  # kubernetes_deployment_v1.db will be updated in-place
Plan: 0 to add, 1 to change, 0 to destroy.
```

> **⚠️ If the plan shows anything else,** especially a `must be replaced` or `will be destroyed` line, stop and tell your TA/professor. Your cluster does not match your files.

### Step 4: Ship it

From your repo root:

```
git add week-5/db.tf week-10/sql.sh week-10/run-k6.sh week-10/k6-stat.sh week-10/throttle.sh week-10/smoke-test.js week-10/ramped-test.js
git status
```

`git status` should list exactly seven files under `Changes to be committed`. Then run the block below. The `sleep 15` gives GitHub time to start the checks. Without it, `gh pr checks` can print `no checks reported` and stop, which does **not** mean they passed. If you still see that message, run the `gh pr checks` line again.

```
git commit -m "feat: add load-test tools and load pg_stat_statements"
git push origin performance-tools
gh pr create --fill
sleep 15
gh pr checks performance-tools --watch
```

When the checks pass, merge it, confirm it merged, and watch the deploy:

```
gh pr merge performance-tools --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The merge check should print `performance-tools MERGED`. If it does not, the merge did not happen. Run `gh pr checks performance-tools` and merge again. In the log you should see `the gate passed`, a plan that says `1 to change`, and `deployed`. Nothing is deleted, so your deploy script does not stop to ask. The `db` pod restarts, because its Deployment uses `Recreate`, so for about half a minute the app cannot reach its database. The data lives on the volume and is not affected. Press `Ctrl+C` when it says `deployed`.

> **⚠️ If the log only says `up to date` after three or four minutes,** the change has not reached `master`. Run `gh pr list --state open`. If `performance-tools` is listed, run the merge command above again. If the log says `SKIPPED` instead, run `git status` and `git branch --show-current`. Modified files, or any branch other than `master`, stop the deploy.

### Step 5: Finish switching it on

The setting is loaded now. The extension still has to be created inside your database, once:

```
kubectl get pods
./week-10/sql.sh 'SHOW shared_preload_libraries'
./week-10/sql.sh 'CREATE EXTENSION IF NOT EXISTS pg_stat_statements'
```

`db` should be `Running` and `1/1`. The `SHOW` should print `pg_stat_statements`, and the last command should print `CREATE EXTENSION`.

> **⚠️ If the `SHOW` prints nothing,** the `db` pod has not restarted with the new setting yet. Check `kubectl get pods` and `tail -n 5 ~/deploy.log`, wait for the deploy to finish, and try again.

### Step 6: Take a baseline

Open the path to Prometheus from Week 6 in a **terminal of its own**, and leave it running:

```
kubectl port-forward --namespace monitoring service/prometheus-server 9090:80
```

In your main terminal, check that your VM can reach the app at its Service address, then run the smoke test. It takes a minute:

```
curl -s http://$(kubectl get service web -o jsonpath='{.spec.clusterIP}'):8080/health
./week-10/run-k6.sh week-10/smoke-test.js baseline
```

The first command should print `{"status":"ok"}`. The second prints k6's full summary first, then ends with a line like `baseline: p50 20 ms | p95 40 ms | 3.0 requests/s | 0.0% failed | 4 KB per response` and `Thresholds: all passed.` Your numbers will differ, and p95 should be far below 500 ms. This is your baseline: a small table and a fast page.

**Take a screenshot of the baseline summary line and the threshold result, and add it to your Google Doc.**

> **⚠️ If the `curl` hangs or prints nothing,** your VM cannot reach the Service address, and the rest of the lab depends on it. Tell your TA/professor.

---

## Part 3: Add Data, and Watch It Slow Down

Your app has a few tickets. Real systems have thousands. This step adds 10,000 synthetic tickets, with titles that start `Seeded ticket`, so you can remove them again at the end:

```
./week-10/sql.sh
./week-10/sql.sh "INSERT INTO tickets (title, description, status, created_at) SELECT 'Seeded ticket ' || g, 'Synthetic description for seeded ticket number ' || g, (ARRAY['open','in_progress','closed'])[1 + (g % 3)], now() - (g || ' minutes')::interval FROM generate_series(1, 10000) g"
./week-10/sql.sh 'ANALYZE tickets'
./week-10/sql.sh
```

The first count shows your tickets, the `INSERT` prints `INSERT 0 10000`, and the last count is 10,000 higher. Now look at what one visit to the home page costs, and run the same smoke test as before:

```
curl -s -o /dev/null -w '%{size_download} bytes in %{time_total} seconds\n' http://$(kubectl get service web -o jsonpath='{.spec.clusterIP}'):8080/
./week-10/run-k6.sh week-10/smoke-test.js seeded
```

The `curl` should report a page of several million bytes, taking a few hundred milliseconds or more. The test ends with `Thresholds: at least one FAILED`, and p95 should be well over 500 ms. Nothing in the code changed. Only the amount of data did.

> **Why 10,000 and not 50,000?** The web container has a 256Mi memory limit from Week 8. Measured on this app, one request for 50,000 tickets needs about 200 MiB of memory, and five at once need about 700 MiB. At that size the pod would be killed for running out of memory, which is a different problem from the one this lab is about. At 10,000 tickets, three users fit comfortably.

**Take a screenshot of the `curl` line and the `seeded` summary with its failed thresholds, and add it to your Google Doc.**

> **Discussion Q3:** The same code was fast with a few tickets and slow with 10,000 more. Why did nobody notice until now? Where in a real project would you have noticed first? And the callout above says 50,000 tickets would have exceeded the memory limit. Which of the Prometheus queries in Part 4 would have shown that, and what would it have looked like?

---

## Part 4: Find Where the Time Goes

The page is slow. The obvious guess is "the database is slow." Test the guess, layer by layer.

### Step 1: Put the app under steady load

Clear what `pg_stat_statements` has recorded so far, then run the smoke test for two minutes, so Prometheus (which looks once a minute) sees it:

```
./week-10/sql.sh 'SELECT pg_stat_statements_reset()'
DURATION=2m ./week-10/run-k6.sh week-10/smoke-test.js unbounded
```

### Step 2: Ask the database

```
./week-10/sql.sh "SELECT calls, round(mean_exec_time::numeric, 1) AS mean_ms, rows, left(query, 45) AS query FROM pg_stat_statements WHERE query ILIKE '%tickets%' AND query NOT ILIKE '%pg_stat_statements%' ORDER BY total_exec_time DESC LIMIT 5"
./week-10/sql.sh 'EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM tickets ORDER BY id DESC'
```

Read the first table. The top row should be `SELECT * FROM tickets ORDER BY id DESC`. You may also see `COPY public.tickets ...` and `LOCK TABLE` rows. Those come from your Week 9 backup job, which runs `pg_dump` every few minutes, and you can ignore them here. Look at `mean_ms`, which should be a few milliseconds, and divide `rows` by `calls`, which should come to about 10,000 rows in every single call. Then read the plan. It should be an `Index Scan Backward using tickets_pkey`, with `rows=10003` and an `Execution Time` of a few milliseconds.

Postgres is doing its job quickly. It simply is being asked for every ticket on every visit.

### Step 3: Ask Prometheus about the web pod and the VM

Wait about a minute after the test ends, so Prometheus has scraped it, then ask five questions. The first is how many CPU cores the busiest web pod used. You have two web pods, and each has its own 0.5-core limit, so the query looks at one pod at a time, not the total. The second is how often it was held back by its CPU limit. The third is its memory in MiB, the fourth is whether it restarted, and the last is how busy the whole VM was:

```
./week-6/pq.sh 'max(sum by (pod) (rate(container_cpu_usage_seconds_total{container="web"}[3m])))'
./week-10/throttle.sh unbounded
./week-6/pq.sh 'max(container_memory_working_set_bytes{container="web"}) / 1024 / 1024'
./week-6/pq.sh 'sum(kube_pod_container_status_restarts_total{container="web"})'
./week-6/pq.sh '1 - avg(rate(node_cpu_seconds_total{mode="idle"}[3m]))'
```

You should see each web pod using a fair part of its 0.5-core limit, often around 0.2 to 0.3 cores, and still being held back in about half or more of its CPU periods. That looks odd at first: how can a pod under its limit be held back? The limit is enforced every 100 ms, not on average. One request for this page needs about a third of a second of CPU. It uses the pod's 50 ms of allowance early in each slice and then waits for the next slice, again and again. Averaged over three minutes, the pod looks only partly busy. Memory should be well below 256 MiB, restarts should not have grown, and the VM as a whole should still have some idle CPU. In USE terms, the web pod's CPU is saturated, because each request queues for CPU time, and its memory and the database are not.

**Take a screenshot of the `pg_stat_statements` table, the `EXPLAIN` output, and the five Prometheus answers, and add them to your Google Doc.**

### Step 4: Put it together

You now have one request seen from three places:

| Layer | What you measured |
| --- | --- |
| The user (k6) | p95 of one to a few seconds, with a page of several megabytes |
| The database | a few milliseconds per query, but about 10,000 rows returned each time |
| The web pod | throttled in most of its CPU periods, because each request is a burst of CPU work |

Almost all of the time is not in the database. It is in the web pod, building and sending a huge page. A database tuning session would have made a 5 ms query 4 ms and changed nothing the user could feel.

> **Discussion Q4:** Postgres took about 5 ms and the request took hundreds. Where did the rest go? The web pod is also being throttled. Would raising its CPU limit be the right fix? Say what it would change, what it would hide, and what you would measure to find out.

---

## Part 5: Fix the Query

The cheapest request is the one that asks for less. The page asks for every ticket. A person can read only a screenful, so the page should ask for the newest 50. This is a change to the app, so it goes through the same loop as everything else: edit, build an image, get it into k3s, point OpenTofu at it, and ship a pull request.

### Step 1: Change the app

Create a branch first, so the edits are on it from the start. Then make two small edits, one to the query and one to the page heading, which would otherwise say `Tickets (50)` as if that were the total. Both commands are safe to run twice:

```
cd ~/inet4031-<your-username>
git checkout -b bound-the-query
git branch --show-current
sed -i 's/SELECT \* FROM tickets ORDER BY id DESC"/SELECT * FROM tickets ORDER BY id DESC LIMIT 50"/' week-4/app/app.py
sed -i 's/<h2>Tickets ({{ tickets|length }})<\/h2>/<h2>Latest tickets ({{ tickets|length }})<\/h2>/' week-4/app/templates/index.html
git diff --stat
grep -n 'LIMIT' week-4/app/app.py
```

`git branch --show-current` should print `bound-the-query`. `git diff --stat` should list exactly two files, each with one changed line, and `grep` should show one line ending in `LIMIT 50")`.

> **⚠️ If `git diff --stat` lists nothing,** the query line in your `app.py` is different from the starter's, perhaps because you edited it in an earlier week. Open `week-4/app/app.py`, find the `SELECT * FROM tickets` line, and add `LIMIT 50` inside the quotes by hand.

### Step 2: Build the image and put it in k3s

Your cluster runs an image you built locally, so a new version has to be built and imported by hand. Give it a new tag, `v2`, instead of overwriting `latest`. A new tag is a change OpenTofu can see, and it keeps the old image around if you need to go back:

```
docker compose -f week-4/docker-compose.yml build web
docker tag week-4-web:latest week-4-web:v2
docker save week-4-web:v2 -o /tmp/web-v2.tar
sudo k3s ctr images import /tmp/web-v2.tar
rm /tmp/web-v2.tar
sudo k3s crictl images | grep week-4-web
```

The last command should list `week-4-web` twice, with the tags `latest` and `v2`.

> **⚠️ Do this before you open the pull request.** If the pull request deploys a tag that k3s does not have, the new web pods cannot start, and the app goes down until you import the image.

### Step 3: Point OpenTofu at the new image

```
sed -i 's#week-4-web:latest#week-4-web:v2#' week-5/web.tf
grep -n 'image ' week-5/web.tf
cd week-5
tofu fmt -check
tofu plan -no-color | grep -E '^ +# .* (will be|must be)|^Plan:'
cd ..
```

`grep` should show `docker.io/library/week-4-web:v2`, and `tofu fmt -check` should print nothing. The plan should be one `will be updated in-place` line for `web` and `Plan: 0 to add, 1 to change, 0 to destroy.`

### Step 4: Ship it

```
git add week-4/app/app.py week-4/app/templates/index.html week-5/web.tf
git status
```

`git status` should list exactly three files under `Changes to be committed`. Then:

```
git commit -m "fix: show only the newest 50 tickets on the home page"
git push origin bound-the-query
gh pr create --fill
sleep 15
gh pr checks bound-the-query --watch
```

When the checks pass, merge it, confirm it merged, and watch the deploy:

```
gh pr merge bound-the-query --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The merge check should print `bound-the-query MERGED`. The log should end with `deployed`, and nothing is deleted, so there is no `BLOCKED`. Press `Ctrl+C`, then wait for the new web pods:

```
kubectl rollout status deployment/web
```

It should end with `successfully rolled out`.

### Step 5: Measure again

```
curl -s -o /dev/null -w '%{size_download} bytes in %{time_total} seconds\n' http://$(kubectl get service web -o jsonpath='{.spec.clusterIP}'):8080/
./week-10/run-k6.sh week-10/smoke-test.js fixed
```

The page should now be tens of thousands of bytes, not millions, and the test should end with `Thresholds: all passed.` and a p95 close to your baseline, even though the table still holds 10,000 more tickets than it did.

**Take a screenshot of the `curl` line and the `fixed` summary, and add it to your Google Doc.**

> **Discussion Q5:** The home page now shows 50 tickets. What did your users lose, and how would you give it back without bringing the problem back? Why did asking for less beat adding an index here, and beat simply giving the web pod more CPU?

---

## Part 6: When It Really Is the Database

The fix above was not an index, because this page's query already uses the primary key. Here is a query where the database would be the problem. Imagine a dashboard that shows the ten newest open tickets. Nothing in your app runs this query yet, so the load tests will not change. The point is to see how Postgres behaves, and what to look for when it is the slow part.

```
./week-10/sql.sh "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM tickets WHERE status = 'open' ORDER BY created_at DESC LIMIT 10"
```

Look for `Seq Scan on tickets`, a `Filter` line, `Rows Removed by Filter`, and the `Buffers` number. Postgres read the whole table, threw away what did not match, and sorted the rest, to hand back ten rows. Now give it a way to jump straight to them:

```
./week-10/sql.sh 'CREATE INDEX IF NOT EXISTS idx_tickets_status_created ON tickets (status, created_at DESC)'
./week-10/sql.sh 'ANALYZE tickets'
./week-10/sql.sh "EXPLAIN (ANALYZE, BUFFERS) SELECT * FROM tickets WHERE status = 'open' ORDER BY created_at DESC LIMIT 10"
```

The plan should now say `Index Scan using idx_tickets_status_created`, with `Buffers` in the single digits and an `Execution Time` that is a small fraction of what it was. On this table both times are tiny. Compare the buffers and the ratio, because a sequential scan gets slower in step with the table, and an index scan barely notices.

**Take a screenshot of the two `EXPLAIN` outputs, and add it to your Google Doc.**

> **The index lives only in this database.** You created it by hand, so it is not in your code. If the database is rebuilt, it is gone. Real teams keep indexes in the app's own setup code, so every new database gets them.

> **Discussion Q6:** Indexes make reads faster. What do they cost, and how would you decide whether a particular index is worth it? And the index you just made is not in your repository. What could you change so that a rebuilt database gets it again?

---

## Part 7: The CPU Limit Incident

Now the infrastructure side. Each of your two web pods has a CPU limit of 500m, which means half a core. Imagine it is a bad afternoon. Someone sees the web pod using more CPU than they expected, and "fixes" it by hand with `kubectl`, without a pull request. This is the one place in the course where you do that, on purpose.

### Step 1: The emergency change

```
kubectl set resources deployment/web --limits=cpu=50m
kubectl rollout status deployment/web
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}{"\n"}'
```

The last command should print `50m`. Your app is serving traffic, and the page still loads. Nothing looks broken.

### Step 2: Put it under load

The ramped test raises the load from 5 users to 20 over two minutes. The page is cheap now, so your app should shrug that off. Run it, then the block waits a minute so Prometheus has scraped, then looks. It takes about four minutes in all:

```
./week-10/run-k6.sh week-10/ramped-test.js throttled
sleep 60
./week-10/throttle.sh throttled
./week-6/pq.sh 'max(sum by (pod) (rate(container_cpu_usage_seconds_total{container="web"}[3m])))'
```

The test should end with `Thresholds: at least one FAILED`, and its p95 should be far above what the same test would do with the limit at 500m. Throughput should drop to a fraction of what it was. `throttle.sh` should report that the web pods were held back in most of their CPU periods, more than in Part 4. The busiest pod's CPU use should be tiny, around 0.03 cores: that is two minutes at the 0.05 limit, averaged with the minute you waited. Compare Part 4. There, each request was expensive and the pods still had headroom on average. Here, each request is cheap, and the pods are at their ceiling for the whole test. They are not busy. They are being stopped.

**Take a screenshot of the `throttled` summary and the two Prometheus answers, and add it to your Google Doc.**

### Step 3: See the drift

Your files still say 500m, and the cluster now says 50m. OpenTofu can show you that:

```
cd week-5
tofu plan -no-color | grep -E '^ +# .* (will be|must be)|^Plan:'
cd ..
```

You should see exactly two lines:

```
  # kubernetes_deployment_v1.web will be updated in-place
Plan: 0 to add, 1 to change, 0 to destroy.
```

That is drift: the live cluster no longer matches the files that describe it. Your deploy loop would not have noticed, because it only runs when a new commit arrives. A change by hand can sit there until the next apply quietly overwrites it, or until it causes an outage.

### Step 4: Fix it through OpenTofu

```
cd week-5
tofu apply
cd ..
```

Read the plan it prints. It should show only the CPU limit changing from `50m` back to `500m`. Type `yes`. Then check, and measure again:

```
kubectl rollout status deployment/web
kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}{"\n"}'
./week-10/run-k6.sh week-10/ramped-test.js restored
sleep 60
./week-10/throttle.sh restored
```

The limit should print `500m`. The test should end with `Thresholds: all passed.`, and `throttle.sh` should report a small share, close to zero.

**Take a screenshot of the `restored` summary and the throttle line, and add it to your Google Doc.**

> **Discussion Q7:** You changed the limit by hand and the app kept working. Give two reasons a change like that is worse than a pull request. Then say how you would find out that someone had made one.

> **Discussion Q8:** You saw throttling in Part 4, with the correct 500m limit, and again here with 50m. How can you tell whether throttling is the cause of a slowdown or only a symptom of it? Use what the CPU use and the throughput looked like in each case, compared with the limit.

### Security checkpoint

**Covered:**

- The load test targets your own cluster from your own VM, and the test data is synthetic and removable
- k6 is installed from a pinned version and checked against a published checksum
- Every change to the cluster except one went through a pull request, the gate and the deploy, and the one that did not was found and reverted by OpenTofu
- The database extension was added through your pipeline, and the app change is two lines you reviewed in a diff

**Not covered, worth knowing about:** the home page still does an unbounded amount of work for any caller who asks for it often enough. A page that costs a second of CPU is also a way to keep a server busy on purpose, and nothing here limits how often someone can ask. The index exists only in this one database. Prometheus has no login and no alerts, so nothing tells you about throttling until you look. The k6 test runs on the same VM as the cluster, so it competes with it. The performance check you add next runs only on pull requests that touch certain files.

---

## Part 8: Add a Performance Gate to CI

You found two problems by hand. A check that runs on every relevant pull request would have caught the first one before it merged. This part adds one, with GitHub Actions, using the same smoke test.

### Step 1: Write the workflow

Create a branch, then the file. From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b add-load-test-gate
git branch --show-current
mkdir -p .github/workflows
cat > .github/workflows/load-test.yml << 'EOF'
name: Performance smoke test

on:
  pull_request:
    paths:
      - "week-4/app/**"
      - "week-4/docker-compose.yml"
      - "week-10/smoke-test.js"
      - ".github/workflows/load-test.yml"
  workflow_dispatch:

permissions:
  contents: read

jobs:
  k6:
    name: performance smoke test
    runs-on: ubuntu-latest
    timeout-minutes: 15
    steps:
      - name: Check out the repository
        uses: actions/checkout@3d3c42e5aac5ba805825da76410c181273ba90b1 # v7.0.1
        with:
          persist-credentials: false

      - name: Start the app and its database
        run: |
          cp week-4/.env.example week-4/.env
          docker compose -f week-4/docker-compose.yml up -d --build --wait

      - name: Add 10,000 tickets
        run: |
          set -a
          . week-4/.env
          set +a
          docker compose -f week-4/docker-compose.yml exec -T db psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -c "INSERT INTO tickets (title, description, status, created_at) SELECT 'Seeded ticket ' || g, 'Synthetic description for seeded ticket number ' || g, (ARRAY['open','in_progress','closed'])[1 + (g % 3)], now() - (g || ' minutes')::interval FROM generate_series(1, 10000) g"

      - name: Install k6
        run: |
          curl -fsSL -o /tmp/k6.tgz https://github.com/grafana/k6/releases/download/v2.3.0/k6-v2.3.0-linux-amd64.tar.gz
          echo "39c3117b6af817592dcd0ce4242105c0a7af10948c2a425306f0be8f7a8a8ab1  /tmp/k6.tgz" | sha256sum -c -
          tar -xzf /tmp/k6.tgz -C /tmp
          sudo install -m 0755 /tmp/k6-v2.3.0-linux-amd64/k6 /usr/local/bin/k6

      - name: Run the smoke test
        run: DURATION=30s k6 run --no-color week-10/smoke-test.js

      - name: Show the app log if anything failed
        if: failure()
        run: docker compose -f week-4/docker-compose.yml logs web | tail -n 30

      - name: Stop the app
        if: always()
        run: docker compose -f week-4/docker-compose.yml down -v
EOF
```

What it does:

- **It runs on pull requests that touch the app,** its Compose file, the smoke test, or this workflow. Unlike the checks in Week 8, this one is not required to merge, so it can skip pull requests that cannot affect performance. A required check that a filter skips would block the merge forever, which is why Week 8 had no filter.
- **It starts your Week 4 Compose stack** on a GitHub machine, with the placeholder values from `.env.example`. There are no real secrets in it. `--wait` holds the job until both containers report healthy.
- **It adds 10,000 tickets,** the same way you did, so it tests a realistic table and not an empty one.
- **It installs k6 from the same pinned version and checksum,** and runs the same `smoke-test.js` for 30 seconds. If p95 goes over 500 ms, k6 exits with an error, and the job fails.
- **It always shuts the stack down,** and prints the app's log if anything failed.

### Step 2: Ship it

```
git add .github/workflows/load-test.yml
git status
```

`git status` should list exactly one file under `Changes to be committed`. Then:

```
git commit -m "feat: add a k6 performance gate to pull requests"
git push origin add-load-test-gate
gh pr create --fill
sleep 15
gh pr checks add-load-test-gate --watch
```

This workflow lists itself in its `paths`, so it runs on this very pull request, and it should pass against your fixed app. It takes a few minutes, because it builds the image and starts a database. When the checks pass, merge it, confirm it merged, and watch the deploy:

```
gh pr merge add-load-test-gate --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The merge check should print `add-load-test-gate MERGED`, the plan should say `No changes`, and the log should end with `deployed`. Press `Ctrl+C`.

### Step 3: Try to bring the problem back

Make the mistake again on a branch, and see whether the gate notices. This removes the `LIMIT` from the query and opens a pull request:

```
git checkout -b unbound-the-query
git branch --show-current
sed -i 's/ORDER BY id DESC LIMIT 50"/ORDER BY id DESC"/' week-4/app/app.py
git diff --stat
git add week-4/app/app.py
git commit -m "test: remove the limit from the home page query"
git push origin unbound-the-query
gh pr create --fill
sleep 15
gh pr checks unbound-the-query --watch
```

`git diff --stat` should show one file with one changed line. The ordinary checks from Week 8 should pass. The `performance smoke test` check should fail after a few minutes. See why:

```
gh run list --workflow load-test.yml --branch unbound-the-query --limit 1
gh run view "$(gh run list --workflow load-test.yml --branch unbound-the-query --limit 1 --json databaseId --jq '.[0].databaseId')" --log-failed | grep -E "crossed|'p\(95\)"
```

You should see a `✗ 'p(95)<500'` line with the measured p95, and the `thresholds on metrics 'http_req_duration' have been crossed` line. GitHub would still let you merge this pull request, because the performance check is not on the ruleset's required list. Do not. Close it, and go back:

```
gh pr close unbound-the-query --delete-branch
git checkout master
git branch -D unbound-the-query
```

`git branch -D` may say the branch is already gone, which is fine.

**Take a screenshot of the failed `performance smoke test` check and the threshold line from its log, and add it to your Google Doc.**

> **Discussion Q9:** Would this gate have caught the 50m CPU limit from Part 7? Why or why not? Name one other performance problem it cannot catch, and one situation where it would fail a pull request even though nothing is wrong.

> **Discussion Q10:** The performance check is not required to merge. Should it be? Think about what happens to your team on a day the GitHub runner is slow, and what happens to your users on a day nobody looked at the check.

---

## Part 9: Document What You Built, and Clean Up

### Step 1: A script that checks the whole lab

From your repo root:

```
cd ~/inet4031-<your-username>
git checkout -b document-week-10
git branch --show-current
cat > week-10/check.sh << 'EOF'
#!/usr/bin/env bash
# Check this week's setup and print PASS or FAIL for each item.
# Usage: ./week-10/check.sh

set -u

export PATH="/usr/local/bin:/usr/bin:/bin:$PATH"
export KUBECONFIG="${KUBECONFIG:-$HOME/.kube/config}"

HERE="$(cd "$(dirname "$0")" && pwd)"
ROOT="$HERE/.."
failed=0
ok()  { echo "PASS  $*"; }
bad() { echo "FAIL  $*"; failed=1; }

# Run one SQL statement in the database pod and print just the value.
q() { printf '%s\n' "$1" | kubectl exec -i deploy/db -- sh -c 'psql -U "$POSTGRES_USER" -d "$POSTGRES_DB" -tA' 2>/dev/null; }

# 1. k6 is installed.
if command -v k6 >/dev/null 2>&1; then
  ok "k6 is installed"
else
  bad "k6 is not installed"
fi

# 2. pg_stat_statements is loaded at startup and created in your database.
preload="$(q 'SHOW shared_preload_libraries' || true)"
ext="$(q "SELECT count(*) FROM pg_extension WHERE extname = 'pg_stat_statements'" || true)"
if printf '%s\n' "$preload" | grep -q pg_stat_statements && [ "$ext" = "1" ]; then
  ok "pg_stat_statements is loaded and created"
else
  bad "pg_stat_statements is not set up (loaded: '$preload', created: '$ext')"
fi

# 3. The status index exists.
idx="$(q "SELECT count(*) FROM pg_indexes WHERE indexname = 'idx_tickets_status_created'" || true)"
if [ "$idx" = "1" ]; then
  ok "the index idx_tickets_status_created exists"
else
  bad "the index idx_tickets_status_created does not exist"
fi

# 4. The live page is bounded: it shows at most 50 tickets, however many are in the table.
ip="$(kubectl get service web -o jsonpath='{.spec.clusterIP}' 2>/dev/null || true)"
page="$(curl -s -m 30 "http://${ip}:8080/" 2>/dev/null || true)"
rows="$(printf '%s' "$page" | grep -c '<tr class="status-' || true)"
if [ -n "$page" ] && [ "$rows" -le 50 ]; then
  ok "the live page shows $rows tickets (at most 50)"
else
  bad "the live page is not bounded, or did not answer (rows on the page: $rows)"
fi

# 5 and 6. The web Deployment runs the v2 image with its 500m CPU limit, in the cluster and in the file.
live_cpu="$(kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}' 2>/dev/null || true)"
live_image="$(kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].image}' 2>/dev/null || true)"
if [ "$live_cpu" = "500m" ] && grep -q 'cpu    = "500m"' "$ROOT/week-5/web.tf"; then
  ok "the web CPU limit is 500m in the cluster and in week-5/web.tf"
else
  bad "the web CPU limit is '$live_cpu' in the cluster, and should be 500m in the cluster and in week-5/web.tf"
fi
if [ "${live_image##*:}" = "v2" ] && grep -q 'week-4-web:v2' "$ROOT/week-5/web.tf"; then
  ok "web runs the v2 image, in the cluster and in week-5/web.tf"
else
  bad "web runs '$live_image' in the cluster, and should run week-4-web:v2 in the cluster and in week-5/web.tf"
fi

# 7. OpenTofu and the cluster agree. Exit code 0 means no changes, and 2 means changes are pending.
( cd "$ROOT/week-5" && tofu plan -input=false -lock=false -detailed-exitcode >/dev/null 2>&1 )
rc=$?
if [ "$rc" -eq 0 ]; then
  ok "tofu plan finds no drift"
elif [ "$rc" -eq 2 ]; then
  bad "tofu plan shows changes: the cluster has drifted from your files"
else
  bad "tofu plan could not run (exit code $rc)"
fi

# 8. The performance gate workflow is in the repository, and the smoke test has its threshold.
if [ -f "$ROOT/.github/workflows/load-test.yml" ] && grep -q 'p(95)<500' "$HERE/smoke-test.js"; then
  ok "the load-test workflow is in the repository, and the smoke test has its p95 threshold"
else
  bad ".github/workflows/load-test.yml is missing, or smoke-test.js has no p(95)<500 threshold"
fi

# 9. The last ramped test, after the CPU limit was restored, stayed under 500 ms at the 95th percentile.
p95="$("$HERE/k6-stat.sh" restored p95 2>/dev/null || true)"
if [ -n "$p95" ] && [ "$p95" -lt 500 ]; then
  ok "the saved 'restored' ramped test had a p95 of $p95 ms"
else
  bad "there is no saved 'restored' ramped test under 500 ms (p95: '${p95:-none}')"
fi

if [ "$failed" -eq 0 ]; then
  echo "All checks passed."
else
  echo "Some checks failed."
  exit 1
fi
EOF
chmod +x week-10/check.sh
bash -n week-10/check.sh
./week-10/check.sh
```

You should see nine `PASS` lines and `All checks passed.` The check that `tofu plan` finds no drift takes a few seconds. It is the one that would have caught the hand change from Part 7.

**Take a screenshot of `./week-10/check.sh` passing, and add it to your Google Doc.**

### Step 2: The runbook

A runbook is a short page that tells whoever is on call how to fix a known problem. Yours has the two incidents, with the numbers you measured. First check that the saved results are all there, then write the file:

```
ls -1 ~/.k6-seeded.json ~/.k6-fixed.json ~/.k6-throttled.json ~/.k6-restored.json ~/.throttle-unbounded ~/.throttle-throttled ~/.throttle-restored
```

That should list seven files. If it says one is missing, repeat the step in that part that creates it. Then:

```
cat > week-10/README.md << 'EOF'
# Week 10, End-to-End Performance Investigation

## What this does
- `week-10/smoke-test.js` and `week-10/ramped-test.js` are k6 load tests of the web app. `week-10/run-k6.sh` runs one against the web Service, saves the result under a label, and prints a one-line summary. `week-10/k6-stat.sh` and `week-10/throttle.sh` read saved numbers back.
- `week-5/db.tf` loads `pg_stat_statements` when Postgres starts, so I can see which queries cost the most. `week-10/sql.sh` runs SQL in the database pod.
- `.github/workflows/load-test.yml` starts the app on a GitHub machine, adds 10,000 tickets, and fails a pull request whose p95 is over 500 ms. It is not a required check.
- `week-10/check.sh` checks the whole setup.

## What lives where
| Where | What | Survives deleting the VM? |
| --- | --- | --- |
| This repository | The test scripts, the workflow, the app and OpenTofu changes, this README | Yes |
| GitHub | The performance check on pull requests | Yes |
| The VM | k6, the saved results (`~/.k6-*.json` and `~/.throttle-*`), and the index I created by hand | No |
| Prometheus | The CPU, memory and throttling history | No, it is lost when its pod restarts |

## Runbook 1: the home page asks for every ticket
- **Symptom:** the p95 of the smoke test is over 500 ms after the table grows, the home page is several megabytes, and the web pods are throttled in most of their CPU periods even though their average CPU use is under the limit, because each request is a large burst of CPU work.
- **Root cause:** the home page runs `SELECT * FROM tickets ORDER BY id DESC` with no `LIMIT`. Postgres answers in a few milliseconds, but the web pod has to build a page with every ticket on it, so the work grows with the table.
- **Fix:**
  1. Confirm the query with `pg_stat_statements`. Its `rows` divided by `calls` is about the size of the table.
  2. Add `LIMIT 50` to the query in `week-4/app/app.py`.
  3. Build a new image tag, import it into k3s, and point `week-5/web.tf` at it.
  4. Ship it as a pull request, then run `./week-10/run-k6.sh week-10/smoke-test.js fixed`.
- **Measured:**
  - p95 with 10,000 extra tickets: P95_SEEDED_HERE ms
  - p95 after the fix: P95_FIXED_HERE ms
  - Share of CPU periods throttled during the slow test: THROTTLE_UNBOUNDED_HERE%
  - Target: p95 under 500 ms

## Runbook 2: the web CPU limit is too low
- **Symptom:** the ramped test fails its p95 threshold even though the page is small, throughput drops, and the web pods' CPU use sits at their limit while Prometheus shows most of their CPU periods throttled.
- **Root cause:** the web Deployment's CPU limit was lowered by hand to 50m with `kubectl set resources`. The change was not in Git, so no pull request, gate or scan saw it. `tofu plan` shows it as drift.
- **Fix:**
  1. Confirm the limit with `kubectl get deployment web -o jsonpath='{.spec.template.spec.containers[0].resources.limits.cpu}{"\n"}'`.
  2. See the drift with `cd week-5 && tofu plan`.
  3. Apply it back through OpenTofu with `tofu apply`, and check the limit prints `500m`.
  4. Run `./week-10/run-k6.sh week-10/ramped-test.js restored` and `./week-10/throttle.sh restored`.
- **Measured:**
  - p95 with the 50m limit: P95_THROTTLED_HERE ms
  - p95 after restoring 500m: P95_RESTORED_HERE ms
  - Share of CPU periods throttled with 50m: THROTTLE_THROTTLED_HERE%
  - Share of CPU periods throttled after the fix: THROTTLE_RESTORED_HERE%
  - Target: p95 under 500 ms

## Known limitations
The home page shows only the newest 50 tickets and has no way to page through the rest. Nothing limits how often the page can be requested, and nothing alerts me about throttling. The index `idx_tickets_status_created` exists only in my database, not in code. The k6 tests run on the same VM as the cluster, so they compete with it. The performance check in GitHub is not required to merge, and it cannot see my cluster's CPU limits.
EOF
```

Fill in your measurements, and check that nothing was left blank:

```
sed -i "s|P95_SEEDED_HERE|$(./week-10/k6-stat.sh seeded p95)|; s|P95_FIXED_HERE|$(./week-10/k6-stat.sh fixed p95)|; s|P95_THROTTLED_HERE|$(./week-10/k6-stat.sh throttled p95)|; s|P95_RESTORED_HERE|$(./week-10/k6-stat.sh restored p95)|; s|THROTTLE_UNBOUNDED_HERE|$(cat ~/.throttle-unbounded)|; s|THROTTLE_THROTTLED_HERE|$(cat ~/.throttle-throttled)|; s|THROTTLE_RESTORED_HERE|$(cat ~/.throttle-restored)|" week-10/README.md
grep -c '_HERE' week-10/README.md
grep -n 'Measured' -A 5 week-10/README.md
```

The `grep -c` should print `0`, and the last command should show your numbers. If it printed anything above `0`, open `week-10/README.md` in VS Code and type the numbers in over the `..._HERE` placeholders.

### Step 3: Clean up

Remove the test tickets, and look at what the lab left on your VM:

```
./week-10/sql.sh "DELETE FROM tickets WHERE title LIKE 'Seeded ticket %'"
./week-10/sql.sh
df -h /
kubectl top pods
```

The `DELETE` should print `DELETE 10000`, and the count should be back to your own tickets. The index and the extension stay, and so do the saved results. `kubectl top pods` shows what each pod is using right now. Write the `df` and `kubectl top` numbers in your Google Doc.

---

## Part 10: Branch, Commit, and Open a Pull Request

Same workflow as the last weeks. You are already on the `document-week-10` branch. From your repo root:

```
cd ~/inet4031-<your-username>
git add week-10/check.sh week-10/README.md
git status
```

`git status` should list exactly two files under `Changes to be committed`. Then:

```
git commit -m "docs: add week 10 check script and runbook"
git push origin document-week-10
gh pr create --fill
sleep 15
gh pr checks document-week-10 --watch
```

When the checks pass, merge it, confirm it merged, and watch the deploy:

```
gh pr merge document-week-10 --merge --delete-branch
git checkout master
gh pr list --state merged --limit 1 --json headRefName,state --jq '.[0] | "\(.headRefName) \(.state)"'
tail -f ~/deploy.log
```

The third command should print `document-week-10 MERGED`. The plan should say `No changes`, because nothing in this pull request touches the cluster. When the log says `deployed`, press `Ctrl+C`.

**Take a screenshot of your merged pull request on GitHub, and add it to your Google Doc.**

---

## If Your VM Runs Out of Disk Space

When the VM's disk gets close to full, Kubernetes puts a `disk-pressure` taint on the node, and a tainted node refuses to start any new pod. This lab builds an image and adds data, so check the disk if pods ever stick in `Pending`. The signs are pods stuck in `Pending`, old pods marked `Evicted`, and a deploy that never finishes. Run these to confirm:

```
df -h /
kubectl describe node | grep -E "Taints|DiskPressure"
```

If `Taints` shows `node.kubernetes.io/disk-pressure:NoSchedule`, or `DiskPressure` says `True`, the disk is the problem. Restarting pods will not help until you free space, because the new pods have nowhere they are allowed to go.

### Step 1: Look for space you already have

Your VM's disk is split into a pool of space and a volume carved out of that pool. The installer often carves out less than the whole pool, so unused space may be sitting there. Check:

```
sudo vgs
```

The `VFree` column is the space in the pool that is not yet given to your VM's root volume. If it shows more than about 1G, use it. If it shows `0`, go to Step 3.

### Step 2: Add that space to the root volume

This takes a few seconds, runs while the VM is up, and deletes nothing:

```
sudo lvextend -r -l +100%FREE /dev/ubuntu-vg/ubuntu-lv
df -h /
```

`df` should now show a larger `Size` and a lower `Use%`. This only uses space your virtual machine was already given.

> **⚠️ If `lvextend` says the volume or the path was not found,** run `sudo lvs` and look at the `LV` and `VG` names, then tell your TA/professor. Do not guess at the names.

### Step 3: If there is no free space, clear the safe things

```
sudo du -xh --max-depth=1 / 2>/dev/null | sort -h | tail -6
sudo apt clean
sudo journalctl --vacuum-size=100M
docker builder prune -f
docker image prune -f
df -h /
```

The first command shows what is using the space. The others remove package downloads, old logs, build cache, and unused untagged images. Keep going until `Use%` is comfortably under 80%.

> **⚠️ Do not run these, even if a search result suggests them:**
>
> - `docker system prune -a` or `docker image prune -a`. They delete your `week-4-web` images, and the web app cannot start without them.
> - `sudo k3s crictl rmi --prune`. It removes the images k3s has cached.
> - Anything under `/var/lib/rancher`. Your database volume lives there.
> - `tofu destroy`, or deleting the `db-data` claim. Both delete your data.

If you are still short after this, stop and ask your TA/professor, because the VM's disk may need to be enlarged from VirtualBox or UTM.

### Step 4: Let the pods come back

The taint does not clear the moment space returns. The kubelet waits up to five minutes. Check it:

```
kubectl describe node | grep -E "Taints|DiskPressure"
```

You want `Taints: <none>` and `DiskPressure False`. To skip the wait, run `sudo systemctl restart k3s`, give it a minute or two, and check again. Restarting k3s does not touch your data. Once the taint is gone, the `Pending` pods start by themselves, so do not delete them. You can clear out the old dead ones, which is safe:

```
kubectl delete pods --all-namespaces --field-selector=status.phase=Failed
kubectl delete pods --all-namespaces --field-selector=status.phase=Succeeded
kubectl get pods
kubectl get pods --namespace monitoring
kubectl get pvc
```

After a few minutes `web`, `db` and the three Prometheus pods should be `Running`, and the claim should say `Bound`, which means your data was never touched.

> **⚠️ If `web` shows `ErrImagePull` or `ImagePullBackOff`,** the web image was removed from k3s while the disk was full. Put it back, as in Week 5 Part 5, using the tag your Deployment names (`v2` after Part 5 of this lab):
>
> ```
> docker save week-4-web:v2 -o /tmp/web-image.tar
> sudo k3s ctr images import /tmp/web-image.tar
> rm /tmp/web-image.tar
> ```
>
> If `docker images` does not list `week-4-web` either, run `docker compose -f week-4/docker-compose.yml build web` first.

---

## Deliverables

Screenshots showing:

1. The `baseline` summary line and its threshold result
2. The `curl` line and the `seeded` summary with its failed thresholds
3. The `pg_stat_statements` table, the `EXPLAIN` output, and the five Prometheus answers from Part 4
4. The `curl` line and the `fixed` summary
5. The two `EXPLAIN` outputs from Part 6, before and after the index
6. The `throttled` summary and the two Prometheus answers
7. The `restored` summary and the throttle line
8. The failed `performance smoke test` check and its threshold line
9. `./week-10/check.sh` passing
10. Your merged pull request for the check script and the runbook

Files that should exist in your repo:

- `week-10/sql.sh`, `week-10/run-k6.sh`, `week-10/k6-stat.sh`, `week-10/throttle.sh` and `week-10/check.sh`
- `week-10/smoke-test.js` and `week-10/ramped-test.js`
- `week-10/README.md`
- `.github/workflows/load-test.yml`
- `week-5/db.tf` (with the `args` line) and `week-5/web.tf` (with the `v2` image)
- `week-4/app/app.py` (with `LIMIT 50`) and `week-4/app/templates/index.html`

Things that should **not** appear anywhere in your repo's latest `master`:

- `week-5/terraform.tfvars`, any `.tfstate` file, or `week-5/.terraform/`
- `week-4/.env`
- A `week-4/app/app.py` query without `LIMIT 50`

Leave the performance workflow, the index, k6 and your stack in place when you finish.

Plus answers to all ten discussion questions above, submitted in your Google Doc via Canvas.