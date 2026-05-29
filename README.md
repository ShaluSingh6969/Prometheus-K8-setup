# Prometheus-K8-setup

This Helm chart deploys Prometheus to Kubernetes.

Prometheus in this chart:

- Scrapes metrics from your running applications every 30 seconds
- Stores them on disk using a persistent volume
- Keeps up to 7 days of data before deleting old samples
- Exposes a query API so Grafana can visualize metrics

## Section-by-section breakdown for below values.yml file

```
# Prometheus Helm Values
# Chart: prometheus-community/prometheus
# Labels applied to all resources created by this chart
commonLabels:
  app.kubernetes.io/managed-by: Helm
# Service Accounts - namespace-scoped only
serviceAccounts:
  server:
    create: true
    name: prometheus-server
    annotations: {}
# RBAC - disable all cluster-level permissions
rbac:
  create: false
server:
  # Use namespace-scoped service account
  serviceAccount:
    create: false
    name: prometheus-server
  # Disable cluster-level RBAC
  clusterRole:
    enabled: false
  # Default container for kubectl exec/logs (server has 2 containers)
  podAnnotations:
    kubectl.kubernetes.io/default-container: prometheus-server
  # OpenShift security context (UID set by deploy.sh)
  securityContext:
    runAsNonRoot: true
  # Persistence
  persistentVolume:
    enabled: true
    size: 200Mi
    storageClass: ""  # Use default storage class
  # Retention
  retention: "7d"
  # Resources
  resources:
    limits:
      cpu: 500m
      memory: 512Mi
    requests:
      cpu: 200m
      memory: 256Mi
  # Scrape configuration
  global:
    scrape_interval: 30s
    scrape_timeout: 10s
    evaluation_interval: 30s
# Scrape configs for application
serverFiles:
  prometheus.yml:
    scrape_configs:
      - job_name: 'test-app'
        metrics_path: '/api/metrics'
        kubernetes_sd_configs:
          - role: endpoints
            namespaces:
              names:
                - test-app-dev
        relabel_configs:
          - source_labels: [__meta_kubernetes_service_name]
            action: keep
            regex: test-app
          - source_labels: [__meta_kubernetes_endpoint_port_name]
            action: keep
            regex: http
          - source_labels: [__meta_kubernetes_namespace]
            target_label: namespace
          - source_labels: [__meta_kubernetes_service_name]
            target_label: service
          - source_labels: [__meta_kubernetes_pod_name]
            target_label: pod
# Disable components we don't need
alertmanager:
  enabled: false
prometheus-pushgateway:
  enabled: false
prometheus-node-exporter:
  enabled: false
kube-state-metrics:
  enabled: false
```

### 1. `commonLabels` — Tags for organization

```yaml
commonLabels:
  app.kubernetes.io/managed-by: Helm
```

- **What it does:** Applies the label `app.kubernetes.io/managed-by: Helm` to every resource created by this chart.
- **Why it matters:** This makes it easy to filter and identify all resources managed by Helm or by this Prometheus deployment.

### 2. `serviceAccounts` — Kubernetes identity

```yaml
serviceAccounts:
  server:
    create: true
    name: prometheus-server
```

- **What it does:** Creates a Kubernetes `ServiceAccount` named `prometheus-server`.
- **Why it matters:** ServiceAccounts provide identity for pods and are used when Prometheus queries the Kubernetes API.

### 3. `rbac.create: false` — No cluster-wide permissions

```yaml
rbac:
  create: false
```

- **What it does:** Does not create `ClusterRole` or `ClusterRoleBinding` resources.
- **Why it matters:** Keeps the install more secure by avoiding broad cluster permissions.

> In this setup, Prometheus can only scrape metrics from namespaces and targets you explicitly configure, such as `test-app-dev`.

### 4. `server.securityContext` — Non-root execution

```yaml
securityContext:
  runAsNonRoot: true
```

- **What it does:** Forces the Prometheus container to run as a non-root user.
- **Why it matters:** This is a security best practice and is required by OpenShift.

> Note: A deploy script may set the exact UID for this pod.

### 5. `persistentVolume` — Data storage

```yaml
persistentVolume:
  enabled: true
  size: 200Mi
  storageClass: ""
```

- **What it does:** Creates a persistent volume for Prometheus data.
- **Why it matters:** Without persistent storage, metrics are lost when the pod restarts.

Typical behavior:

- Local dev: uses a local volume on Docker Desktop
- Staging/prod: uses cloud storage such as EBS, Azure Disk, or another storage class

### 6. `retention` — How long to keep data

```yaml
retention: "7d"
```

- **What it does:** Deletes metrics older than 7 days.
- **Why it matters:** Prevents storage from growing without bound while keeping a useful history window.

> For production, consider increasing this to `30d` or `90d`. For local development, `1d` or `3d` may be enough.

### 7. `resources` — CPU and memory limits

```yaml
resources:
  limits:
    cpu: 500m
    memory: 512Mi
  requests:
    cpu: 200m
    memory: 256Mi
```

- **What it does:** Sets Kubernetes resource requests and limits for Prometheus.
- **Why it matters:** Requests reserve capacity, and limits prevent the pod from consuming too much.

Example local settings:

```yaml
resources:
  limits:
    cpu: 200m
    memory: 256Mi
  requests:
    cpu: 50m
    memory: 128Mi
```

### 8. Global scrape timings

```yaml
global:
  scrape_interval: 30s
  scrape_timeout: 10s
  evaluation_interval: 30s
```

- **scrape_interval:** Prometheus scrapes targets every 30 seconds.
- **scrape_timeout:** Waits up to 10 seconds for a response.
- **evaluation_interval:** Evaluates alert rules every 30 seconds.

> For development, you can increase intervals to `60s` or `120s` to reduce load.

### 9. `scrape_configs` — Where metrics are collected from

```yaml
scrape_configs:
  - job_name: "test-app"
    metrics_path: "/api/metrics"
    kubernetes_sd_configs:
      - role: endpoints
        namespaces:
          names:
            - test-app-dev
```

- **job_name:** Identifies this scrape job in Prometheus and Grafana.
- **metrics_path:** The endpoint Prometheus polls for metrics.
- **kubernetes_sd_configs:** Uses Kubernetes service discovery to find targets.
- **role: endpoints:** Scrapes the actual pod endpoints.
- **namespaces.names:** Restricts scraping to the `test-app-dev` namespace.

### 10. `relabel_configs` — Filter and label metrics

```yaml
relabel_configs:
  - source_labels: [__meta_kubernetes_service_name]
    action: keep
    regex: test-app

  - source_labels: [__meta_kubernetes_endpoint_port_name]
    action: keep
    regex: http

  - source_labels: [__meta_kubernetes_namespace]
    target_label: namespace

  - source_labels: [__meta_kubernetes_service_name]
    target_label: service

  - source_labels: [__meta_kubernetes_pod_name]
    target_label: pod
```

- **What it does:** Keeps only metrics from the intended service and adds useful labels.
- **Why it matters:** Helps Grafana query and group metrics by namespace, service, and pod.

### 11. Disabled optional components

```yaml
alertmanager:
  enabled: false
prometheus-pushgateway:
  enabled: false
prometheus-node-exporter:
  enabled: false
kube-state-metrics:
  enabled: false
```

- **alertmanager:** Disabled because alerts are handled separately via Grafana.
- **prometheus-pushgateway:** Disabled because metrics are scraped directly from the application.
- **prometheus-node-exporter:** Disabled because node-level OS metrics are not required.
- **kube-state-metrics:** Disabled because Kubernetes internal object metrics are not needed.
