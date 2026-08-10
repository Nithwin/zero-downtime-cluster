# 🚀 Zero-Downtime Cluster

> High-availability Go web service deployed on Kubernetes with zero-downtime rolling updates.

[![Go Version](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat&logo=go)](https://go.dev/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat&logo=docker)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-RollingUpdate-326CE5?style=flat&logo=kubernetes)](https://kubernetes.io/)
[![License](https://img.shields.io/badge/License-MIT-blue.svg)](LICENSE)

---

## 📌 Overview

**Zero-Downtime Cluster** is a demonstration project showing how to build, containerize, and deploy a Go REST API on a Kubernetes cluster with **zero service interruption** during version upgrades (`v1` → `v2`).

By deploying **3 replica pods** behind a Kubernetes Service and leveraging Kubernetes' default **RollingUpdate** strategy, updates roll out seamlessly while clients experience **100% uptime** and zero connection drops.

---

## 🏗 Architecture & Features

- **Go Lightweight Web API**: Native Go HTTP endpoints (`/`, `/health`, `/version`).
- **Multi-Stage Dockerfile**: Compact Alpine container build (`<15MB`).
- **Kubernetes High Availability**: 3 pod replicas managed via `Deployment` and exposed via `Service` (NodePort / ClusterIP).
- **Zero-Downtime Rolling Updates**: Smooth transition from image version `v1` to `v2` under continuous load.

---

## 🛠️ Prerequisites

Ensure you have the following tools installed locally:

- [Go](https://go.dev/) `v1.26+`
- [Docker](https://www.docker.com/)
- [kubectl](https://kubernetes.io/docs/tasks/tools/)
- A local or remote Kubernetes cluster ([Minikube](https://minikube.sigs.k8s.io/), [Kind](https://kind.sigs.k8s.io/), or K3s)

---

## 🚀 Quick Start

### 1. Run Locally with Go

```bash
# Clone the repository
git clone https://github.com/nithwin/zero-downtime-cluster.git
cd zero-downtime-cluster

# Start the Go server
go run main.go
```

Test the local endpoint in another terminal:

```bash
curl http://localhost:8080/version
# Output: {"version":"v2"}
```

---

### 2. Build & Run with Docker

```bash
# Build the container image
docker build -t zero-downtime-api:v2 .

# Run the container locally
docker run -p 8080:8080 zero-downtime-api:v2
```

---

### 3. Deploy to Kubernetes

Deploy the 3-pod replica set and service:

```bash
# Apply Kubernetes Deployment & Service manifests
kubectl apply -f k8s/deployment.yaml
kubectl apply -f k8s/service.yaml

# Check pod status
kubectl get pods -l app=zero-downtime-api
```

---

## 🧪 Testing Zero-Downtime Upgrades

Follow these steps to observe the zero-downtime transition live:

1. **Port-Forward the Kubernetes Service**:
   ```bash
   sudo kubectl port-forward service/zero-downtime-api 8080:8080
   ```

2. **Start Continuous Monitoring Loop**:
   ```bash
   while true; do curl -s http://localhost:8080/version; echo; sleep 0.5; done
   ```

3. **Perform Rolling Upgrade (v1 → v2)**:
   ```bash
   kubectl set image deployment/zero-downtime-api api=ghcr.io/nithwin/zero-downtime-api:v2
   ```

4. **Observe Response Output**:
   The responses will transition smoothly without dropping a single HTTP request:
   ```text
   {"version":"v1"}
   {"version":"v1"}
   {"version":"v2"}
   {"version":"v2"}
   ```

For detailed metrics and analysis, check out **[EXPERIMENT.md](EXPERIMENT.md)**.

---

## 📁 Repository Structure

```text
zero-downtime-cluster/
├── Dockerfile           # Multi-stage Docker build file
├── EXPERIMENT.md        # Detailed Zero-Downtime rolling update experiment log
├── CODE_OF_CONDUCT.md   # Community Code of Conduct (v2.1)
├── CONTRIBUTING.md      # Contribution guidelines & development workflow
├── LICENSE              # MIT License
├── README.md            # Main project documentation
├── go.mod               # Go module definition
├── k8s/
│   ├── deployment.yaml  # Kubernetes Deployment manifest (3 replicas)
│   ├── pod.yaml         # Standalone Pod manifest for v1 testing
│   └── service.yaml     # Kubernetes Service manifest (NodePort 30080)
└── main.go              # Go HTTP server with health and version endpoints
```

---

## 🤝 Contributing

Contributions, issues, and feature requests are welcome! Please read our [CONTRIBUTING.md](CONTRIBUTING.md) guide before getting started.

---

## 📜 License

Distributed under the MIT License. See [LICENSE](LICENSE) for details.
