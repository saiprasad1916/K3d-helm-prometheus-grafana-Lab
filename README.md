# K3d + Helm: Standalone Prometheus & Grafana Monitoring Lab

This repository provides a step-by-step guide and custom Helm configuration files (`prometheus-values.yaml` and `grafana-values.yaml`) to deploy **Prometheus** and **Grafana** as independent Helm releases inside a multi-node **k3d** Kubernetes cluster in **GitHub Codespaces**.

---

## Architecture Overview

- **Kubernetes Runtime:** `k3d` (1 control-plane server node + 2 worker agent nodes)
- **Package Manager:** `Helm` (v3/v4)
- **Monitoring Stack (Separate Releases):**
  - `prometheus-community/prometheus` (configured via `prometheus-values.yaml`)
  - `grafana/grafana` (configured via `grafana-values.yaml`)
- **Service Exposure:** `ClusterIP` accessed via `kubectl port-forward`

---

## Repository Structure

```text
.
├── prometheus-values.yaml   # Custom Helm values for standalone Prometheus
├── grafana-values.yaml      # Custom Helm values for standalone Grafana + datasource
└── README.md                # Lab setup and deployment guide
```

---

## Prerequisites

- A GitHub account with **GitHub Codespaces** enabled
- CLI tools installed in the environment:
  - `docker` (pre-installed in Codespaces)
  - `kubectl`
  - `helm`
  - `k3d`

---

## Step-by-Step Setup Guide

### Step 1: Install `k3d`

Download and install `k3d` using split URL variables:

```bash
HOST="://githubusercontent.com"
REPO="k3d-io/k3d/main/install.sh"
curl -s "https://HOST/{REPO}" | sudo bash

k3d version
```

### Step 2: Create a Multi-Node `k3d` Cluster

Spin up a cluster named `monitoring-lab` with 1 server node and 2 agent nodes:

```bash
k3d cluster create monitoring-lab \
  --servers 1 \
  --agents 2
```

Verify that all 3 nodes are `Ready`:

```bash
kubectl get nodes
```

### Step 3: Add Official Helm Repositories

Add both the `prometheus-community` and `grafana` Helm repositories and update your local cache:

```bash
P_SUB="prometheus-community"
G_SUB="grafana"
DOM="github.io"
PATH_NAME="helm-charts"

helm repo add prometheus-community "https://\${P_SUB}.DOM/{PATH_NAME}"
helm repo add grafana "https://\${G_SUB}.DOM/{PATH_NAME}"
helm repo update
```

### Step 4: Configure `prometheus-values.yaml`

Create `prometheus-values.yaml` with persistent volumes, Alertmanager, and Pushgateway disabled, while keeping `kube-state-metrics` and `prometheus-node-exporter` enabled for cluster and node telemetry:

```bash
cat <<EOF > prometheus-values.yaml
server:
  persistentVolume:
    enabled: false

kube-state-metrics:
  enabled: true

prometheus-node-exporter:
  enabled: true

alertmanager:
  enabled: false

prometheus-pushgateway:
  enabled: false
EOF
```

### Step 5: Configure `grafana-values.yaml`

Create `grafana-values.yaml` using a `ClusterIP` service, disabled persistence, a custom admin password, and automatic provisioning of the internal Prometheus Kubernetes DNS endpoint (`http://cluster.local`):

```bash
SVC="prometheus-server"
NS="monitoring"
DOMAIN="svc.cluster.local:80"

cat <<EOF > grafana-values.yaml
replicas: 1

adminPassword: "admin123"

persistence:
  enabled: false

service:
  type: ClusterIP

datasources:
  datasources.yaml:
    apiVersion: 1
    datasources:
      - name: Prometheus
        type: prometheus
        url: "http://\${SVC}.NS.{DOMAIN}"
        access: proxy
        isDefault: true
EOF
```

### Step 6: Install Prometheus and Grafana via Helm

Deploy both charts into the `monitoring` namespace using their respective `values.yaml` files:

```bash
# 1. Install Prometheus
helm install prometheus prometheus-community/prometheus \
  --namespace monitoring \
  --create-namespace \
  -f prometheus-values.yaml

# 2. Install Grafana
helm install grafana grafana/grafana \
  --namespace monitoring \
  -f grafana-values.yaml
```
<img width="1917" height="1067" alt="image" src="https://github.com/user-attachments/assets/4b3668c8-7185-42b9-98bc-1fb3b07ed1b4" />

Verify both Helm releases and check that all pods are `Running`:

```bash
helm list -n monitoring
kubectl get pods -n monitoring
```
<img width="1920" height="1080" alt="Screenshot (74)" src="https://github.com/user-attachments/assets/fd2202d4-eeb9-49c8-aab5-701e70c2ba3c" />

### Step 7: Access Prometheus & Grafana UIs

Because both services are configured as `ClusterIP`, forward their internal port `80` to local ports `9090` and `3000`:

```bash
kubectl port-forward -n monitoring svc/prometheus-server 9090:80 &
kubectl port-forward -n monitoring svc/grafana 3000:80 &
```
<img width="1917" height="1021" alt="image" src="https://github.com/user-attachments/assets/6966b82e-77f4-40ee-8779-08acd546ca9a" />

Open the **Ports** tab in GitHub Codespaces and launch both URLs in your browser:
- **Prometheus UI:** Port `9090`
- **Grafana UI:** Port `3000`
  - **Username:** `admin`
  - **Password:** `admin123`
  <img width="1920" height="1080" alt="Screenshot (75)" src="https://github.com/user-attachments/assets/f8ed0ec7-515d-47ee-9b27-b7f0d7843ccc" />

  <img width="1920" height="1080" alt="Screenshot (76)" src="https://github.com/user-attachments/assets/f5ca48c4-fb30-46b5-a5c7-42322441b568" />

  <img width="1920" height="1080" alt="Screenshot (77)" src="https://github.com/user-attachments/assets/541d1a3a-2ec1-4135-ab24-f912191f766e" />


*(In Grafana, navigate to **Connections → Data sources → Prometheus** to verify the pre-configured connection.)*

---

## Cleanup

To tear down the lab environment completely:

## Cleanup

> **Important:** Make sure all your files (`prometheus-values.yaml`, `grafana-values.yaml`, `README.md`) are committed and pushed to GitHub **before** cleaning up.

### 1. Delete the `k3d` Cluster
Remove the local Kubernetes cluster and all monitoring resources:

```bash
k3d cluster delete monitoring-lab
```

### 2. Stop & Delete the GitHub Codespace (Save Free Quota)
GitHub Codespaces deducts from your monthly free usage allowance for both **active compute hours** and **persistent storage** (even when a Codespace is stopped). To avoid consuming your free quota after finishing the lab:

1. Go to your repository on GitHub.
2. Click the **`...` (More options)** menu next to your active Codespace.
3. Click **Stop codespace** and then **Delete** to completely release compute and storage resources.

