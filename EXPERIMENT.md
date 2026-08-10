# 🔬 Experiment: Zero-Downtime Kubernetes Rolling Update

This document details the step-by-step experiment conducted to demonstrate **Zero-Downtime Deployments** using Go, Docker, and Kubernetes Rolling Updates across a 3-pod replica set.

---

## 🎯 Experiment Goal

The primary objective of this experiment is to upgrade a live HTTP web application from **`v1`** to **`v2`** in a Kubernetes cluster with **0% downtime** and **zero failed requests** during the rollout process.

---

## 🏗️ Architecture & Component Setup

- **Backend Application**: Go HTTP server exposing:
  - `GET /` - Root status message.
  - `GET /health` - Health check status (`{"status":"OK"}`).
  - `GET /version` - Version indicator (`{"version":"v1"}` -> `{"version":"v2"}`).
- **Container Registry**: Container images built with multi-stage Alpine Dockerfile:
  - Image `v1`: `ghcr.io/nithwin/zero-downtime-api:v1`
  - Image `v2`: `ghcr.io/nithwin/zero-downtime-api:v2`
- **Kubernetes Resources**:
  - **Deployment (`zero-downtime-api`)**: Set to **3 replicas** ensuring high availability.
  - **Service (`zero-downtime-api`)**: NodePort service routing traffic on port `8080`.

---

## 🚀 Step-by-Step Execution Guide

### Step 1: Initial Deployment (`v1`)

Deploy 3 pod replicas running version `v1` to the Kubernetes cluster:

```bash
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml
```

Verify that all 3 pods are in the `Running` state:

```bash
kubectl get pods -l app=zero-downtime-api
```

*Sample Output:*
```text
NAME                                 READY   STATUS    RESTARTS   AGE
zero-downtime-api-6d4b9b7884-2x9zp   1/1     Running   0          45s
zero-downtime-api-6d4b9b7884-7lqmn   1/1     Running   0          45s
zero-downtime-api-6d4b9b7884-9v4kl   1/1     Running   0          45s
```

---

### Step 2: Establish Traffic Tunneling & Monitoring

Open **Terminal 1** to forward service traffic locally:

```bash
sudo kubectl port-forward service/zero-downtime-api 8080:8080
```

Open **Terminal 2** to run continuous HTTP GET requests hitting the `/version` endpoint every `0.5` seconds:

```bash
while true; do curl -s http://localhost:8080/version; echo; sleep 0.5; done
```

*Initial Live Output (Version 1):*
```json
{"version":"v1"}
{"version":"v1"}
{"version":"v1"}
{"version":"v1"}
```

---

### Step 3: Trigger Rolling Update to Version `v2`

While traffic is continuously flowing in Terminal 2, update the deployment image from `v1` to `v2`:

```bash
kubectl set image deployment/zero-downtime-api api=ghcr.io/nithwin/zero-downtime-api:v2
```
*Alternatively, update `k8s/deployment.yaml` image tag to `v2` and run `kubectl apply -f k8s/deployment.yaml`.*

Observe Kubernetes performing the rolling update:

```bash
kubectl rollout status deployment/zero-downtime-api
```

---

## 📊 Live Traffic Output Log

Below is the actual terminal capture during the live rollout transition from **`v1`** to **`v2`**:

```text
{"version":"v1"}
{"version":"v1"}
{"version":"v1"}
Handling connection for 8080
Handling connection for 8080
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
{"version":"v2"}
```

---

## ✅ Experiment Results & Analysis

| Metric | Result |
| :--- | :--- |
| **Initial Replicas** | 3 Pods (`v1`) |
| **Final Replicas** | 3 Pods (`v2`) |
| **HTTP Request Success Rate** | 100% (0 dropped requests) |
| **Downtime Observed** | 0 ms |
| **Deployment Strategy** | Kubernetes RollingUpdate |

### How Kubernetes Achieved Zero Downtime
1. **Incremental Replacement**: Kubernetes spawns new `v2` pods while keeping active `v1` pods serving requests.
2. **Traffic Routing**: The Kubernetes Service automatically stops routing traffic to terminating `v1` pods once new `v2` pods report readiness.
3. **High Availability**: Maintaining `replicas: 3` guarantees capacity is available throughout the entire rollout window.
