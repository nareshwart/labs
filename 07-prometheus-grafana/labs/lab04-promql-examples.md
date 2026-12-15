# Lab 04: PromQL Practical Examples

Run these in the Prometheus **Graph** page (`http://127.0.0.1:9090/graph`), switching between **Table** (current snapshot) and **Graph** (trend over time).

> [!NOTE]
> **Part 1** queries work immediately with the `prometheus` and `node` (`node_exporter`) jobs configured in [Lab 02](./lab02-prometheus-configuration.md). If you named your job differently (e.g., `vm-nodes`), update `job="node"` accordingly. **Parts 2 & 3** are bonus reference queries for application, database, and Kubernetes exporters.

---

## Part 1 — Ready-to-Run Host & Prometheus Queries (Labs 01–02)

### 1. Target Health & Scrape Status

Check whether every configured target is reachable (`1` = UP, `0` = DOWN):

```promql
up
```

Check only `node_exporter` hosts:

```promql
up{job="node"}
```

Find only targets that are currently **DOWN**:

```promql
up == 0
```

Count how many healthy targets are UP per job:

```promql
count by (job) (up == 1)
```

---

### 2. Host CPU & System Load

**CPU usage % per host** (takes idle rate averaged across CPU cores and flips it to busy %):

```promql
100 * (1 - avg by (instance) (rate(node_cpu_seconds_total{mode="idle"}[5m])))
```

**CPU breakdown by mode** (`user`, `system`, `iowait`) for a specific host:

```promql
100 * avg by (mode) (rate(node_cpu_seconds_total{mode!="idle"}[5m]))
```

**1-minute load average normalized by CPU cores** (values `> 1.0` mean more runnable tasks than CPU cores):

```promql
node_load1 / count by (instance) (node_cpu_seconds_total{mode="idle"})
```

---

### 3. Host Memory

**Available memory in GB** per host:

```promql
node_memory_MemAvailable_bytes / 1024 / 1024 / 1024
```

**Memory used %** per host:

```promql
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
```

**Swap space used %** per host:

```promql
100 * (1 - (node_memory_SwapFree_bytes / node_memory_SwapTotal_bytes))
```

---

### 4. Disk & Filesystem

**Filesystem used %** (excluding temporary and container filesystems):

```promql
100 * (
  1 - (
    node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs", mountpoint!=""}
    /
    node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs", mountpoint!=""}
  )
)
```

**Alert-style check — filesystems over 80% full:**

```promql
100 * (
  1 - (
    node_filesystem_avail_bytes{fstype!~"tmpfs|overlay|squashfs", mountpoint!=""}
    /
    node_filesystem_size_bytes{fstype!~"tmpfs|overlay|squashfs", mountpoint!=""}
  )
) > 80
```

**Disk read / write throughput (bytes/sec)** per host:

```promql
sum by (instance) (rate(node_disk_read_bytes_total[5m]))
sum by (instance) (rate(node_disk_written_bytes_total[5m]))
```

---

### 5. Network Traffic

**Network receive rate in MB/s** per host (excluding loopback `lo`):

```promql
sum by (instance) (rate(node_network_receive_bytes_total{device!="lo"}[5m])) / 1024 / 1024
```

**Network transmit rate in MB/s** per host (excluding loopback `lo`):

```promql
sum by (instance) (rate(node_network_transmit_bytes_total{device!="lo"}[5m])) / 1024 / 1024
```

---

### 6. Prometheus Self-Monitoring

**HTTP request rate by Prometheus handler:**

```promql
sum by (handler) (rate(prometheus_http_requests_total[5m]))
```

**Active time series stored in memory (TSDB head):**

```promql
prometheus_tsdb_head_series
```

---

## Part 2 — Application & Database Exporter Examples (Optional)

> These examples require an application or exporter (such as `postgres_exporter` or `mysqld_exporter`) to be configured and scraped in `prometheus.yaml`.

### Application HTTP Request Rate & 5xx Error %

```promql
# Requests per second by job
sum by (job) (rate(http_requests_total[5m]))

# Percentage of 5xx errors
100 * (
  sum by (job) (rate(http_requests_total{status=~"5.."}[5m]))
  /
  sum by (job) (rate(http_requests_total[5m]))
)
```

*(Replace `http_requests_total` and `status` with the exact metric/label names your app exports.)*

### Database Exporter Health

```promql
# PostgreSQL exporter (1 = database reachable)
pg_up

# MySQL exporter (1 = database reachable)
mysql_up
```

---

## Part 3 — Kubernetes Monitoring Examples (Optional)

> Kubernetes queries require **kube-state-metrics** and/or **kubelet / cAdvisor** metrics to be scraped by Prometheus. Kubernetes service discovery alone finds targets—it does not generate pod/deployment metrics by itself.

### Pod Health & Restarts (`kube-state-metrics`)

```promql
# Pod count by namespace and phase
count by (namespace, phase) (
  kube_pod_status_phase{phase=~"Pending|Running|Succeeded|Failed|Unknown"} == 1
)

# Pods currently NOT Ready
kube_pod_status_ready{condition="true"} == 0

# Pending pods per namespace
sum by (namespace) (kube_pod_status_phase{phase="Pending"} == 1)

# Containers stuck in CrashLoopBackOff
kube_pod_container_status_waiting_reason{reason="CrashLoopBackOff"} == 1

# Container restarts in the last 1 hour
sum by (namespace, pod) (
  increase(kube_pod_container_status_restarts_total[1h])
)
```

### Deployments, DaemonSets, HPA & Nodes (`kube-state-metrics`)

```promql
# Deployments with unavailable replicas (using explicit label matching)
kube_deployment_spec_replicas
- on (namespace, deployment)
kube_deployment_status_replicas_available > 0

# Directly list deployments reporting unavailable replicas
kube_deployment_status_replicas_unavailable > 0

# DaemonSet pods unavailable
kube_daemonset_status_number_unavailable > 0

# Nodes reporting NotReady
kube_node_status_condition{condition="Ready", status="false"} == 1

# HPA desired minus current replicas
kube_horizontalpodautoscaler_status_desired_replicas
- on (namespace, horizontalpodautoscaler)
kube_horizontalpodautoscaler_status_current_replicas
```

### Container CPU, Memory & Storage (`kubelet` / `cAdvisor`)

```promql
# CPU usage in cores by pod & container
sum by (namespace, pod, container) (
  rate(container_cpu_usage_seconds_total{container!="", container!="POD"}[5m])
)

# CPU usage in cores by namespace
sum by (namespace) (
  rate(container_cpu_usage_seconds_total{namespace!="", container!="", container!="POD"}[5m])
)

# Working-set memory (bytes) by pod
sum by (namespace, pod) (
  container_memory_working_set_bytes{container!="", container!="POD"}
)

# Working-set memory (bytes) by namespace
sum by (namespace) (
  container_memory_working_set_bytes{namespace!="", container!="", container!="POD"}
)

# PersistentVolumeClaim (PVC) usage %
100 * (kubelet_volume_stats_used_bytes / kubelet_volume_stats_capacity_bytes)
```

---

## Troubleshooting: "Empty query result"

If a query returns no data:
1. Open `http://127.0.0.1:9090/targets` and confirm the target is **UP**.
2. Run `up` and verify the exact `job` and `instance` labels.
3. Type the metric prefix in the expression box to confirm the metric exists on that target.
4. Check that your time range covers recent scrapes (and wait ~1–2 minutes after starting a new target before `rate(...[5m])` has enough points).

---

## Next Steps
- Continue to [Lab 05: Kubernetes API Monitoring](./lab05-kube-api-monitoring.md), or proceed to [Lab 06: Install Grafana](./lab06-grafana-installation.md) and visualize these queries on dashboards in [Lab 08: Create a Grafana Dashboard](./lab08-grafana-dashboard.md).
