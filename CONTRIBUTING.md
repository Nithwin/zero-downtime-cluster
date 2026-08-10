# Contributing to Zero-Downtime Cluster

Thank you for your interest in contributing to the **Zero-Downtime Cluster** project! We welcome contributions from developers of all skill levels.

---

## 📋 Table of Contents

1. [Code of Conduct](#code-of-conduct)
2. [How to Contribute](#how-to-contribute)
3. [Development Workflow](#development-workflow)
4. [Testing Zero-Downtime Deployments](#testing-zero-downtime-deployments)
5. [Pull Request Process](#pull-request-process)
6. [Coding Guidelines](#coding-guidelines)

---

## 📜 Code of Conduct

This project adheres to the [Contributor Covenant Code of Conduct](CODE_OF_CONDUCT.md). By participating, you are expected to uphold this code. Please report unacceptable behavior to the project maintainers.

---

## 🛠️ How to Contribute

### Reporting Bugs
If you encounter a bug or unexpected failure during a deployment test:
- Open a GitHub Issue.
- Include details about your environment (Kubernetes version, Docker version, OS).
- Provide logs from `kubectl logs` and the steps to reproduce the issue.

### Suggesting Features
Enhancements to the Go API, deployment strategies (e.g., Canary deployments, Blue-Green deployments), or Kubernetes manifests are welcome. Please open an issue first to discuss your idea.

---

## 💻 Development Workflow

1. **Fork and Clone the Repository**:
   ```bash
   git clone https://github.com/nithwin/zero-downtime-cluster.git
   cd zero-downtime-cluster
   ```

2. **Run Locally**:
   ```bash
   go run main.go
   ```

3. **Build Docker Image**:
   ```bash
   docker build -t zero-downtime-api:local .
   ```

4. **Deploy to Kubernetes**:
   ```bash
   kubectl apply -f k8s/deployment.yaml
   kubectl apply -f k8s/service.yaml
   ```

---

## 🧪 Testing Zero-Downtime Deployments

Before submitting a PR that affects Kubernetes manifests or server code:
1. Spin up a 3-replica deployment (`v1`).
2. Run a continuous curl polling loop:
   ```bash
   while true; do curl -s http://localhost:8080/version; echo; sleep 0.5; done
   ```
3. Upgrade the deployment image to `v2` (`kubectl apply -f k8s/deployment.yaml`).
4. Ensure zero requests fail during the transition.

---

## 🔀 Pull Request Process

1. Create a feature branch off `main`:
   ```bash
   git checkout -b feature/your-feature-name
   ```
2. Keep commits clean and self-contained with clear commit messages.
3. Submit a Pull Request describing your changes and verification steps.
4. Maintainers will review your PR and provide feedback.

---

## 📐 Coding Guidelines

- **Go**: Follow standard `gofmt` conventions and keep standard library usage minimal where applicable.
- **Kubernetes**: Ensure all YAML manifests validate against standard Kubernetes schemas and specify resource constraints/ports explicitly.
