# 🚀 Zero-Downtime Cluster

> High-availability Go web service deployed on Kubernetes with zero-downtime rolling updates and automatic failure protection.

[![Go Version](https://img.shields.io/badge/Go-1.26+-00ADD8?style=flat&logo=go)](https://go.dev/)
[![Docker](https://img.shields.io/badge/Docker-Containerized-2496ED?style=flat&logo=docker)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-RollingUpdate-326CE5?style=flat&logo=kubernetes)](https://kubernetes.io/)
[![Google Cloud Terraform Badge](https://img.shields.io/badge/Google%20Cloud-Terraform%20Skill%20Badge-4285F4?style=flat&logo=googlecloud&logoColor=white)](https://www.skills.google/public_profiles/dda6f2ac-6026-4ef3-83ca-4d45bda4577f/badges/26611351)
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

## 🏁 Project Vision, Conclusion & Verified Terraform Certification

### 💡 Project Vision & Architecture Pivot
The original objective of this project was to provision and host a high-availability Go microservice application directly on **Google Cloud Platform (GCP)** using **Terraform (Infrastructure as Code)** and **Google Kubernetes Engine (GKE)**.

To avoid incurring personal cloud infrastructure costs and requiring credit card billing, the project strategy was executed in two complementary parts:
1. **Local Kubernetes Validation**: The zero-downtime rolling updates (`v1` → `v2`) and failure isolation mechanisms (`v3` → `v4`) were tested and verified locally using Docker and Kubernetes.
2. **Terraform & GCP Skills Mastery**: Terraform provisioning and GCP cloud skills were mastered and verified separately through Google Cloud Skills Boost labs.

---

### 🏆 Verified Google Cloud Skill Badge

- **Badge Name**: Build Infrastructure with Terraform on Google Cloud
- **Issuing Platform**: Google Cloud Skills Boost
- **Public Profile Badge Verification**: [View Official Google Skill Badge](https://www.skills.google/public_profiles/dda6f2ac-6026-4ef3-83ca-4d45bda4577f/badges/26611351)

[![Build Infrastructure with Terraform on Google Cloud](https://img.shields.io/badge/Google%20Cloud-Build%20Infrastructure%20with%20Terraform-4285F4?style=for-the-badge&logo=googlecloud&logoColor=white)](https://www.skills.google/public_profiles/dda6f2ac-6026-4ef3-83ca-4d45bda4577f/badges/26611351)

#### Skills Verified by this Certification:
- **Infrastructure as Code (IaC)**: Writing declarative HCL configurations for resource management.
- **Google Cloud Resource Provisioning**: Automating Compute Engine instances, VPC networks, Cloud Storage, and Firewall rules.
- **State Management**: Managing local state and remote backends (`gcs` Cloud Storage buckets).
- **Terraform Modules**: Structuring reusable, modular Terraform code.

---

### 📘 How to Earn this Skill Badge (Step-by-Step)

Google Cloud Skills Boost provides temporary GCP sandbox credentials during labs, allowing you to complete hands-on Terraform training without needing a personal credit card or billing account.

1. **Sign Up**: Register on [Google Cloud Skills Boost](https://www.cloudskillsboost.google/).
2. **Enroll in Quest**: Enroll in the **[Build Infrastructure with Terraform on Google Cloud](https://www.cloudskillsboost.google/quests/159)** skill badge quest.
3. **Complete Hands-on Labs**:
   - Practice initializing (`terraform init`), planning (`terraform plan`), and applying (`terraform apply`) configurations.
   - Configure remote state backends using Google Cloud Storage (`gcs`).
   - Construct reusable custom Terraform modules.
4. **Pass the Challenge Lab**: Successfully complete the final unguided Challenge Lab where you independently write and deploy Terraform code against automated grading checks.
5. **Publish Your Verified Badge**: Once completed, unlock the badge on your [Public Google Skills Profile](https://www.skills.google/public_profiles/dda6f2ac-6026-4ef3-83ca-4d45bda4577f/badges/26611351).

---

## 🤝 Contributing

Contributions are welcome! Please review [CONTRIBUTING.md](CONTRIBUTING.md) before submitting pull requests or opening issues.

---

## 📜 License

Distributed under the MIT License. See [LICENSE](LICENSE) for full details.
