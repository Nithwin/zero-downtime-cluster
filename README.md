# 🚀 Zero-Downtime Cluster

> High-availability Go web service deployed on Kubernetes with zero-downtime rolling updates and automatic failure protection.

[![Go Version](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat&logo=go)](https://go.dev/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat&logo=docker)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-RollingUpdate-326CE5?style=flat&logo=kubernetes)](https://kubernetes.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 📌 Overview

**Zero-Downtime Cluster** is a production-grade demonstration showing how to build, containerize, and deploy a Go REST API on a Kubernetes cluster with:
1. **Zero Service Interruption** during smooth version upgrades (`v1` → `v2` / `v3`).
2. **Automatic Failure Protection** when a broken version (`v4`) is deployed.

By deploying **3 replica pods** behind a Kubernetes Service and leveraging Kubernetes' **RollingUpdate** deployment strategy, valid updates roll out seamlessly, while buggy releases are automatically isolated—keeping the active application 100% operational and safe from crashing.

---

## 🏗 Architecture & Core Principles

- **Go Web Service**: Lightweight HTTP endpoints (`/`, `/health`, `/version`).
- **Multi-Stage Docker Container**: Micro Alpine binary (<15MB).
- **Kubernetes High Availability**: 3 pod replicas managed via `Deployment` and exposed through a `Service` (NodePort/ClusterIP).
- **Automated Rollout Protection**: Rolling updates halt instantly if a new pod fails readiness or container startup checks (`RunContainerError` / `CrashLoopBackOff`).

---

## 🛠️ Prerequisites

- [Go](https://go.dev/) `v1.26+`
- [Docker](https://www.docker.com/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- Local/Remote Kubernetes cluster ([Minikube](https://minikube.sigs.k8s.io/), [Kind](https://kind.sigs.k8s.io/), or K3s)

---

## 🚀 Quick Start

### 1. Run Locally with Go

```bash
git clone https://github.com/nithwin/zero-downtime-cluster.git
cd zero-downtime-cluster

go run main.go
```

Test endpoint:
```bash
curl http://localhost:8080/version
# Output: {"version":"v4"}
```

---

### 2. Build & Run with Docker

```bash
docker build -t zero-downtime-api:v4 .

docker run -p 8080:8080 zero-downtime-api:v4
```

---

### 3. Deploy to Kubernetes

```bash
# Apply Kubernetes Deployment & Service
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Monitor pods
kubectl get pods -l app=zero-downtime-api
```

---

## 🔬 Empirical Experiments

### 🧪 Experiment 1: Seamless Rolling Update (`v1` → `v2`)

* **Scenario**: Upgrading live deployment from `v1` to `v2` under constant traffic.
* **Result**: Zero dropped requests. Version responses transitioned smoothly from `v1` to `v2`.

```text
{"version":"v1"}
{"version":"v1"}
{"version":"v2"}
{"version":"v2"}
```

---

### 🛡️ Experiment 2: Broken Release Protection (`v3` → `v4`)

* **Scenario**: Deploying a broken image version (`v4`) containing an invalid container entrypoint (`CMD ["./do-not-exist"]`).
* **Observation**:
  - The new `v4` pod (`zero-downtime-api-c66cf96c9-ttpmw`) threw `RunContainerError` / `CrashLoopBackOff`.
  - Kubernetes automatically paused rollout and refrained from terminating existing healthy pods.
  - **Result**: The 3 active `v3` pods (`8qbrd`, `m9dvh`, `r8qbd`) remained `1/1 Running` and served 100% of live traffic without downtime or crashes!

```text
NAME                                READY   STATUS              RESTARTS      AGE
zero-downtime-api-c66cf96c9-ttpmw   0/1     RunContainerError   3 (43s ago)   89s
zero-downtime-api-fccc864fd-8qbrd   1/1     Running             0             13m
zero-downtime-api-fccc864fd-m9dvh   1/1     Running             0             13m
zero-downtime-api-fccc864fd-r8qbd   1/1     Running             0             13m
```

👉 **For detailed step-by-step logs and analysis, see [EXPERIMENT.md](EXPERIMENT.md).**

---

## 📁 Repository Structure

```text
zero-downtime-cluster/
├── Dockerfile           # Multi-stage Dockerfile
├── EXPERIMENT.md        # Detailed Zero-Downtime & Fault Tolerance experiment log
├── CODE_OF_CONDUCT.md   # Community Code of Conduct
├── CONTRIBUTING.md      # Contribution guidelines
├── LICENSE              # MIT License
├── README.md            # Main project documentation
├── go.mod               # Go module file
├── k8s/
│   ├── deployment.yaml  # Kubernetes Deployment manifest (3 replicas)
│   ├── pod.yaml         # Standalone Pod manifest for v1 testing
│   └── service.yaml     # Kubernetes Service manifest
└── main.go              # Go HTTP REST API server
```

---

## 🏁 Project Conclusion & Next Steps

### 🎯 Key Outcomes Achieved
- **Zero-Downtime Resilience**: Proven via local Kubernetes cluster experiments (`v1` → `v2` rolling update).
- **Fault-Tolerant Deployment Isolation**: Validated automatic isolation of faulty builds (`v4` missing binary execution failure) without affecting active production traffic (`v3`).
- **Cost-Effective Local Validation**: Simulated enterprise-grade cloud Kubernetes behavior locally (via Minikube/Docker) without requiring paid cloud infrastructure or credit cards.

### 🗺️ Future Roadmap & Next Learning Milestones
- **Infrastructure as Code (IaC)**: Learning **Terraform** to automate infrastructure provisioning.
- **Google Cloud Skill Boosts**: Transitioning to hands-on Google Cloud Skill Boost labs to gain practical Terraform experience and earn verified Google Cloud Terraform skill badges as proof of proficiency.

---

## 🤝 Contributing

Contributions are welcome! Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting pull requests or opening issues.

---

## 📜 License

Distributed under the MIT License. See [LICENSE](LICENSE) for full details.
