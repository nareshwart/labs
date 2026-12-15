# Lab 05: Standalone Prometheus Monitoring for Kubernetes

## 1. ServiceAccount & RBAC

Prometheus requires permissions to discover Kubernetes resources and scrape metrics.

### ServiceAccount
```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: prometheus
  namespace: monitoring
```

### ClusterRole
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: prometheus
rules:
- apiGroups: [""]
  resources:
  - nodes
  - nodes/proxy
  - services
  - endpoints
  - pods
  - namespaces
  verbs: ["get", "list", "watch"]
- apiGroups: [""]
  resources:
  - configmaps
  verbs: ["get"]
- nonResourceURLs: ["/metrics"]
  verbs: ["get"]
```

### ClusterRoleBinding
```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: prometheus
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: prometheus
subjects:
- kind: ServiceAccount
  name: prometheus
  namespace: monitoring
```

---

## 2. Long-lived Token Secret Discussion

Prometheus running outside the cluster or as a standalone deployment may require a service account token.

### Create Token Secret
```yaml
apiVersion: v1
kind: Secret
metadata:
  name: prometheus-token
  namespace: monitoring
  annotations:
    kubernetes.io/service-account.name: prometheus
type: kubernetes.io/service-account-token
```

Retrieve token:

```bash
kubectl get secret prometheus-token -n monitoring \
-o jsonpath='{.data.token}' | base64 -d
```

This token can be used inside `prometheus.yml` for API authentication.

---

## 3. API Server Monitoring

The Kubernetes API Server exposes metrics on `/metrics`.

Example scrape job:

```yaml
- job_name: kubernetes-apiservers

  kubernetes_sd_configs:
  - role: endpoints

  scheme: https

  tls_config:
    insecure_skip_verify: true
    #ca_file: /etc/prometheus/pki/ca.crt

  bearer_token_file: /etc/prometheus/pki/token

  relabel_configs:
  - source_labels:
    - __meta_kubernetes_namespace
    - __meta_kubernetes_service_name
    action: keep
    regex: default;kubernetes
```

---

## 4. Kubelet Monitoring

Kubelet provides node-level metrics.

```yaml
- job_name: kubernetes-kubelet

  scheme: https

  kubernetes_sd_configs:
  - role: node

  bearer_token_file: /etc/prometheus/pki/token

  tls_config:
    insecure_skip_verify: true
    #ca_file: /etc/prometheus/pki/ca.crt

  relabel_configs:
  - action: labelmap
    regex: __meta_kubernetes_node_label_(.+)
```

---

## 5. cAdvisor Monitoring

cAdvisor provides container-level CPU, memory, filesystem and network metrics.

```yaml
- job_name: kubernetes-cadvisor

  scheme: https

  metrics_path: /metrics/cadvisor

  kubernetes_sd_configs:
  - role: node

  bearer_token_file: /etc/prometheus/pki/token

  tls_config:
    #ca_file: /etc/prometheus/pki/ca.crt
    insecure_skip_verify: true
```

Common metrics:

- container_cpu_usage_seconds_total
- container_memory_usage_bytes
- container_fs_usage_bytes
- container_network_receive_bytes_total

---

## 6. Node Exporter Monitoring

Install Node Exporter on all worker nodes.

deploy the node exporter DS

```yaml
apiVersion: apps/v1
kind: DaemonSet
metadata:
  name: node-exporter
  namespace: monitoring
  labels:
    app: node-exporter
spec:
  selector:
    matchLabels:
      app: node-exporter
  template:
    metadata:
      labels:
        app: node-exporter
    spec:
      hostNetwork: true
      hostPID: true

      containers:
      - name: node-exporter
        image: prom/node-exporter:v1.8.2

        args:
        - --path.rootfs=/host

        ports:
        - containerPort: 9100
          hostPort: 9100
          name: metrics

        securityContext:
          privileged: true

        volumeMounts:
        - name: root
          mountPath: /host
          readOnly: true

      volumes:
      - name: root
        hostPath:
          path: /
---
apiVersion: v1
kind: Service
metadata:
  name: node-exporter
  namespace: monitoring
spec:
  selector:
    app: node-exporter
  ports:
  - name: metrics
    port: 9100
    targetPort: 9100
```

Prometheus job:

```yaml
- job_name: node-exporter

  static_configs:
  - targets:
    - 10.0.0.11:9100
    - 10.0.0.12:9100
    - 10.0.0.13:9100
```

---

## 7. Application Monitoring

Applications must expose metrics in Prometheus format.

Example Spring Boot:

```properties
management.endpoints.web.exposure.include=health,info,prometheus
management.endpoint.prometheus.enabled=true
```

Application scrape job:

```yaml
- job_name: application

  kubernetes_sd_configs:
  - role: pod

  relabel_configs:
  - source_labels:
    [__meta_kubernetes_pod_annotation_prometheus_io_scrape]
    action: keep
    regex: true

  - source_labels:
    [__meta_kubernetes_pod_annotation_prometheus_io_port]
    action: replace
    target_label: __address__
    regex: (.+)
```

Example annotations:

```yaml
annotations:
  prometheus.io/scrape: "true"
  prometheus.io/port: "8080"
```

---

## 8. Complete prometheus.yml

```yaml
global:
  scrape_interval: 15s
  evaluation_interval: 15s

scrape_configs:

- job_name: kubernetes-apiservers
  kubernetes_sd_configs:
  - role: endpoints
  scheme: https
  bearer_token_file: /etc/prometheus/pki/token
  tls_config:
    ca_file: /etc/prometheus/pki/ca.crt

- job_name: kubernetes-kubelet
  kubernetes_sd_configs:
  - role: node
  scheme: https
  bearer_token_file: /etc/prometheus/pki/token
  tls_config:
    ca_file: /etc/prometheus/pki/ca.crt

- job_name: kubernetes-cadvisor
  kubernetes_sd_configs:
  - role: node
  metrics_path: /metrics/cadvisor
  scheme: https
  bearer_token_file: /etc/prometheus/pki/token
  tls_config:
    ca_file: /etc/prometheus/pki/ca.crt

- job_name: node-exporter
  static_configs:
  - targets:
    - 10.0.0.11:9100
    - 10.0.0.12:9100

- job_name: application
  kubernetes_sd_configs:
  - role: pod
```

---

## 9. PromQL Examples

### Cluster Health

```promql
up
```

```promql
count(up)
```

### Node CPU Utilization

```promql
100 - (avg by(instance)(rate(node_cpu_seconds_total{mode="idle"}[5m])) * 100)
```

### Node Memory Utilization

```promql
100 * (1 - (node_memory_MemAvailable_bytes / node_memory_MemTotal_bytes))
```

### Filesystem Usage

```promql
100 * (
1 - node_filesystem_avail_bytes/node_filesystem_size_bytes
)
```

### Pod CPU Usage

```promql
sum(rate(container_cpu_usage_seconds_total[5m])) by (pod)
```

### Pod Memory Usage

```promql
sum(container_memory_usage_bytes) by (pod)
```

### Network Receive Traffic

```promql
rate(container_network_receive_bytes_total[5m])
```

### Network Transmit Traffic

```promql
rate(container_network_transmit_bytes_total[5m])
```

### Restarting Pods

```promql
increase(kube_pod_container_status_restarts_total[1h])
```

### API Server Latency

```promql
histogram_quantile(
0.99,
rate(apiserver_request_duration_seconds_bucket[5m])
)
```

---

## Next Steps
- Continue to [Lab 06: Install Grafana](./lab06-grafana-installation.md) to set up dashboards for your Prometheus metrics.
