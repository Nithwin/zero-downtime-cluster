# 🔬 Kubernetes Zero-Downtime & Fault Tolerance Experiments

This document records the empirical experiments conducted on the **Zero-Downtime Cluster** to demonstrate high availability, zero-downtime rolling updates, and fault tolerance during faulty releases.

---

## 📑 Table of Experiments

1. [Experiment 1: Zero-Downtime Rolling Update (`v1` → `v2`)](#-experiment-1-zero-downtime-rolling-update-v1--v2)
2. [Experiment 2: Resilience & Broken Release Protection (`v3` → `v4`)](#-experiment-2-resilience--broken-release-protection-v3--v4)

---

## 🧪 Experiment 1: Zero-Downtime Rolling Update (`v1` → `v2`)

### 🎯 Objective
Upgrade an active HTTP web application running on Kubernetes from **`v1`** to **`v2`** with **0% downtime** and **zero dropped requests** during continuous live traffic.

### 🏗 Setup
- **Replicas**: 3 pods running version `v1` (`ghcr.io/nithwin/zero-downtime-api:v1`).
- **Service**: Kubernetes NodePort Service (`zero-downtime-api`) on port `8080`.
- **Traffic Generation**: Continuous HTTP GET request loop executing every `0.5s`.

### 🚀 Execution Steps

1. **Deploy Initial Version (`v1`)**:
   ```bash
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   ```

2. **Forward Traffic & Poll Endpoint**:
   ```bash
   sudo kubectl port-forward service/zero-downtime-api 8080:8080
   while true; do curl -s http://localhost:8080/version; echo; sleep 0.5; done
   ```

3. **Trigger Rolling Update to Version `v2`**:
   ```bash
   kubectl set image deployment/zero-downtime-api api=ghcr.io/nithwin/zero-downtime-api:v2
   ```

### 📊 Observed Traffic Output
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
```

### ✅ Key Takeaways
- Kubernetes created new `v2` pods and waited for container startup before switching service traffic.
- **Success Rate**: 100% (0 failed HTTP calls).

---

## 🛡️ Experiment 2: Resilience & Broken Release Protection (`v3` → `v4`)

### 🎯 Objective
Test cluster fault tolerance when a broken or non-executable release image (**`v4`**) is pushed to the cluster while production (**`v3`**) is serving live traffic. Verify that `v3` remains completely safe from crashing or taking downtime.

### 🏗 Setup & Failure Mechanism
- **Active Release**: `v3` running across 3 healthy pods (`fccc864fd-8qbrd`, `fccc864fd-m9dvh`, `fccc864fd-r8qbd`).
- **Faulty Release (`v4`)**: Image built with an invalid entrypoint (`CMD ["./do-not-exist"]`), triggering container execution failure upon pod startup.

### 🚀 Execution Steps

1. **Deploy `v4` Broken Image**:
   ```bash
   kubectl set image deployment/zero-downtime-api api=ghcr.io/nithwin/zero-downtime-api:v4
   ```

2. **Watch Pod Status**:
   ```bash
   sudo kubectl get pods -w
   ```

### 📊 Live Terminal Output

```text
NAME                                READY   STATUS    RESTARTS   AGE
zero-downtime-api-fccc864fd-8qbrd   1/1     Running   0          11m
zero-downtime-api-fccc864fd-m9dvh   1/1     Running   0          11m
zero-downtime-api-fccc864fd-r8qbd   1/1     Running   0          11m
zero-downtime-api-c66cf96c9-ttpmw   0/1     Pending   0          0s
zero-downtime-api-c66cf96c9-ttpmw   0/1     Pending   0          0s
zero-downtime-api-c66cf96c9-ttpmw   0/1     ContainerCreating   0          0s
zero-downtime-api-c66cf96c9-ttpmw   0/1     RunContainerError   0          8s
zero-downtime-api-c66cf96c9-ttpmw   0/1     RunContainerError   1 (0s ago)   9s
zero-downtime-api-c66cf96c9-ttpmw   0/1     CrashLoopBackOff    1 (1s ago)   10s
zero-downtime-api-c66cf96c9-ttpmw   0/1     RunContainerError   2 (1s ago)   25s
```

Checking cluster status after 89 seconds:

```text
NAME                                READY   STATUS              RESTARTS      AGE
zero-downtime-api-c66cf96c9-ttpmw   0/1     RunContainerError   3 (43s ago)   89s
zero-downtime-api-fccc864fd-8qbrd   1/1     Running             0             13m
zero-downtime-api-fccc864fd-m9dvh   1/1     Running             0             13m
zero-downtime-api-fccc864fd-r8qbd   1/1     Running             0             13m
```

### 🔍 Deep Dive Analysis

| Metric | Active Production (`v3`) | Faulty Update (`v4`) |
| :--- | :--- | :--- |
| **Pod Identifiers** | `8qbrd`, `m9dvh`, `r8qbd` | `c66cf96c9-ttpmw` |
| **Pod Status** | `1/1 Running` (Healthy) | `0/1 RunContainerError` / `CrashLoopBackOff` |
| **Uptime Impact** | **0% Downtime** (100% operational) | Rollout Paused by K8s |
| **Traffic Handling** | Handled all incoming requests | Received 0 requests |

#### Why the Application Stayed Safe:
1. **Health & Readiness Gates**: Kubernetes checks if newly spawned pods reach the `Running` and `Ready` state before terminating any old pods.
2. **Rollout Auto-Pause**: Because pod `c66cf96c9-ttpmw` crashed with `RunContainerError`, Kubernetes automatically paused the deployment rollout.
3. **Zero Impact on `v3`**: All 3 active `v3` pods remained untouched and continued serving 100% of user traffic without interruption or performance degradation.
