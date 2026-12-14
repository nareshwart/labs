# Lab 03: PromQL Step-by-Step

## What Is PromQL?

**PromQL (Prometheus Query Language)** is the built-in query language used to read, filter, calculate, and aggregate time-series metrics stored in Prometheus.

- Just like **SQL** lets you ask questions about rows in a database, **PromQL** lets you ask live questions about your servers and apps (such as *"Which servers are down?"*, *"How much RAM is free?"*, or *"What is the CPU usage % over the last 5 minutes?"*).
- Both the **Prometheus UI** and **Grafana dashboards** (and Prometheus **alerting rules**) use PromQL expressions to fetch and visualize data.

---

### 1. What Does Prometheus Actually Store?
Every few seconds, Prometheus scrapes `/metrics` from targets (like `node_exporter`) and stores lines that look like this:

```text
node_memory_MemAvailable_bytes{job="node", instance="localhost:9100"}   3892142080
└──────────────┬─────────────┘ └─────────────────┬──────────────────┘   └────┬────┘
          Metric Name                         Labels                      Value
```

- **Metric Name:** *What* is being measured (e.g., available memory, CPU seconds, target health).
- **Labels (`{key="value"}`):** Tags that tell *which* machine, job, CPU core, or disk the number belongs to.
- **Value:** The number recorded at that timestamp.

### 2. The Only Two Metric Types You Need to Know First

| Type | Behavior | Real-World Analogy | How to Query It |
|---|---|---|---|
| **Gauge** | Goes **up and down** | Car speedometer, free RAM, temperature | Query it **directly** (`node_memory_MemAvailable_bytes`) |
| **Counter** | **Only goes up** (resets to `0` on restart) | Car odometer (total miles driven) | Wrap it in **`rate(...[5m])`** or **`increase(...[1h])`** |

> [!TIP]
> **Rule of thumb:** If a metric name ends in **`_total`** (like `node_cpu_seconds_total`), it is almost always a **Counter** — don't read its raw number directly; check how fast it is increasing with `rate()`.

---

## Step 1 — Open Prometheus UI & Run Your First Query

1. Open the Prometheus web UI in your browser: `http://127.0.0.1:9090/graph` (or replace `127.0.0.1` with your Prometheus VM's IP).
2. Notice the two result tabs below the query box:
   - **Table:** Shows the **latest single value** right now (best while learning!).
   - **Graph:** Draws values **over time** as a line chart.
3. Type this in the expression box and click **Execute**:

```promql
up
```

Switch to the **Table** tab. You will see rows like:

| Element | Value |
|---|---|
| `up{instance="localhost:9090", job="prometheus"}` | `1` |
| `up{instance="localhost:9100", job="node"}` | `1` |

- `1` means Prometheus scraped the target successfully (**UP**).
- `0` means the scrape failed (**DOWN**).

---

## Step 2 — Filter Results Using Labels (`{...}`)

Usually you don't want *all* targets — you want specific ones. Put label filters inside curly braces `{ }`:

### Exact Match (`=`)
Show health **only** for your `node` job:

```promql
up{job="node"}
```

*(If you named your job `vm-nodes` in `prometheus.yaml`, use `job="vm-nodes"`.)*

### Filter Out Unwanted Items (`!=` and `!~`)
Let's inspect free disk space on your Linux host:

```promql
node_filesystem_avail_bytes
```

You'll notice dozens of noisy virtual filesystems (`tmpfs`, `overlay`, `squashfs`). Clean them out using regex non-match (`!~`):

```promql
node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs"}
```

### All 4 Label Matchers

| Matcher | Meaning | Example |
|---|---|---|
| `=` | Equals (exact) | `{job="node"}` |
| `!=` | Does not equal | `{device!="lo"}` |
| `=~` | Matches regex | `{mountpoint=~"/|/var"}` |
| `!~` | Does not match regex | `{fstype!~"tmpfs\|overlay"}` |

Combine multiple filters with commas (both conditions must match):

```promql
node_cpu_seconds_total{job="node", mode="idle"}
```

> [!WARNING]
> Always use **double quotes `"..."`** around label values (`{job="node"}`). Single quotes like `{job='node'}` will cause a syntax error in PromQL!

---

## Step 3 — Instant vs. Range Vectors (`[5m]`)

Look closely at the difference between these two queries:

1. **Instant Vector** (no brackets) — *"Give me the latest 1 value right now"*:
   ```promql
   node_cpu_seconds_total{mode="idle"}
   ```
   Works in both **Table** and **Graph** tabs.

2. **Range Vector** (with `[5m]`) — *"Give me ALL raw samples from the last 5 minutes"*:
   ```promql
   node_cpu_seconds_total{mode="idle"}[5m]
   ```
   Try running this in the **Table** tab — you will see a list of timestamped values (`@1734160000`, `@1734160015`, ...). Now click **Graph** — Prometheus refuses to draw it (`Error executing query: invalid expression type "range vector"`), because a chart needs **one number per timestamp**, not a list!

**Why does `[5m]` exist?** You pass a range vector into functions like `rate()` or `increase()` so Prometheus can calculate how much a counter changed over those 5 minutes.

---

## Step 4 — Measure Speed & Totals on Counters (`rate` & `increase`)

Run this raw counter in the **Graph** tab:

```promql
node_network_receive_bytes_total{device!="lo"}
```

Notice the line only climbs upward — it shows *total bytes since the server booted*, which doesn't tell you how busy the network is **right now**.

Now wrap it in **`rate(...[5m])`** to calculate **per-second speed**:

```promql
rate(node_network_receive_bytes_total{device!="lo"}[5m])
```

- Now the graph shows **bytes received per second** over a 5-minute smoothing window.
- Want **total bytes received in the last 1 hour** instead of per-second speed? Use **`increase`**:

```promql
increase(node_network_receive_bytes_total{device!="lo"}[1h])
```

---

## Step 5 — Combine Series with Aggregations (`sum`, `avg`, `count`)

Run this query in the **Table** tab:

```promql
rate(node_cpu_seconds_total{mode="idle"}[5m])
```

If your VM has 2 or 4 CPU cores, you get **one row per core** (`cpu="0"`, `cpu="1"`, ...). To collapse those cores into a single host average, use **`avg`**:

```promql
avg(rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

Look at the result — it combined *everything* into one unnamed number `{}` and threw away the `instance` label! If you have 3 servers, they would all merge into one line.

To keep one line **per server**, add **`by (instance)`**:

```promql
avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))
```

### Common Aggregations

| Function | What It Does | Example |
|---|---|---|
| `sum` | Adds values together | `sum by (instance) (rate(node_network_receive_bytes_total{device!="lo"}[5m]))` |
| `avg` | Calculates average | `avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m]))` |
| `count` | Counts number of series | `count by (job) (up == 1)` |
| `min` / `max` | Finds lowest / highest value | `max by (instance) (node_filesystem_avail_bytes)` |

---

## Step 6 — Do Math & Filter with Conditions

PromQL supports standard arithmetic (`+`, `-`, `*`, `/`) and comparisons (`==`, `!=`, `>`, `<`, `>=`, `<=`).

### Example A: Convert Bytes to Gigabytes (GB)
`node_memory_MemAvailable_bytes` returns raw bytes (hard to read). Divide by `1024^3`:

```promql
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
```

### Example B: Calculate Memory Used Percentage
Let's build it piece by piece:

1. Fraction of memory **free**:
   ```promql
   node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes
   ```
2. Fraction of memory **used** (`1 - free`):
   ```promql
   1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)
   ```
3. Multiply by `100` for **percentage**:
   ```promql
   100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
   ```

### Example C: Find Only Problems (Alerting Mindset)
Comparisons act as filters — they return **only** the series that match the condition:

```promql
# Show only targets that are DOWN
up == 0

# Show only hosts using more than 80% memory
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes)) > 80
```

*(If nothing is down or over 80%, Prometheus returns `Empty query result` — which means everything is healthy!)*

---

## Step 7 — Put Everything Together (CPU Usage %)

Now read this real-world CPU usage query from **inside out**:

```promql
100 * (
  1 - avg by (instance) (
    rate(node_cpu_seconds_total{mode="idle"}[5m])
  )
)
```

1. `node_cpu_seconds_total{mode="idle"}` → Pick only idle CPU counters.
2. `[5m]` → Look at the last 5 minutes of samples.
3. `rate(...)` → Convert counter into idle seconds per second (a number from `0.0` to `1.0` per core).
4. `avg by (instance) (...)` → Average across all CPU cores, keeping 1 value per server (`instance`).
5. `1 - ...` → Flip idle fraction into **busy** fraction (`1 - 0.85 idle = 0.15 busy`).
6. `100 * (...)` → Convert to percentage (`15%` CPU used).

---

## Step 8 — Practice Exercises

Try writing these queries yourself in `http://127.0.0.1:9090/graph` before expanding the answers:

1. **Show `up` status only for the `prometheus` job.**
2. **Show total RAM (`node_memory_MemTotal_bytes`) in Megabytes (MB).**
3. **Count how many targets are currently UP (`up == 1`) per `job`.**
4. **Show network transmit speed in Megabytes per second (MB/s) per `instance`, excluding `lo`.**

<details>
<summary>Click to view solutions</summary>

1. ```promql
   up{job="prometheus"}
   ```
2. ```promql
   node_memory_MemTotal_bytes / 1024 / 1024
   ```
3. ```promql
   count by (job) (up == 1)
   ```
4. ```promql
   sum by (instance) (rate(node_network_transmit_bytes_total{device!="lo"}[5m])) / 1024 / 1024
   ```

</details>

---

## Common Beginner Mistakes Cheat Sheet

| Mistake | Why It Fails / Looks Wrong | Fix |
|---|---|---|
| Graphing `metric[5m]` directly | Range vectors return multiple points per series | Wrap in `rate(metric[5m])` or `increase(metric[5m])` |
| Using `rate()` on a Gauge (like `node_memory_MemAvailable_bytes`) | `rate()` treats drops as counter resets and spikes wildly | Query Gauges directly without `rate()` |
| Using `{job='node'}` (single quotes) | PromQL requires double quotes for string literals | Use `{job="node"}` |
| `sum(rate(...))` without `by (...)` | Merges all servers into one total number | Add `by (instance)` or `by (job)` |

---

## Next Steps
- Practice ready-to-run host, exporter, and Kubernetes queries in [Lab 04: PromQL Practical Examples](./lab04-promql-examples.md).
