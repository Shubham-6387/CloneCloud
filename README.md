# 🚀 CloneCloud – End-to-End DevSecOps CI/CD Platform

<p align="center">
  <img src="https://img.shields.io/badge/DevSecOps-Automation-blue?style=for-the-badge">
  <img src="https://img.shields.io/badge/Jenkins-CI/CD-red?style=for-the-badge&logo=jenkins">
  <img src="https://img.shields.io/badge/Docker-Containers-blue?style=for-the-badge&logo=docker">
  <img src="https://img.shields.io/badge/Kubernetes-Orchestration-326CE5?style=for-the-badge&logo=kubernetes">
  <img src="https://img.shields.io/badge/Prometheus-Monitoring-orange?style=for-the-badge&logo=prometheus">
  <img src="https://img.shields.io/badge/Grafana-Dashboard-F46800?style=for-the-badge&logo=grafana">
</p>

<p align="center">
  <img width="900" src="images/clonecloud-banner.png">
</p>

---

## 🌟 Overview

CloneCloud is a cloud-native DevSecOps platform that automates software delivery, security validation, Kubernetes deployment, monitoring, and self-healing infrastructure for the PowerHub Fitness & Nutrition Application.

---

## 🏗️ Architecture

```text
Developer
    │
    ▼
GitHub Repository
    │
    ▼
Jenkins Pipeline
    │
    ├── npm audit
    ├── Trivy Scan
    │
    ▼
Docker Build
    │
    ▼
Helm Deployment
    │
    ▼
Kubernetes Cluster
    │
 ┌──┴─────┐
 ▼        ▼
Frontend Backend
 │         │
 └──┬──────┘
    ▼
Prometheus
    ▼
Grafana
```

---

## ⚙️ Tech Stack

| Category | Technologies |
|-----------|-------------|
| Source Control | GitHub |
| CI/CD | Jenkins |
| Containerization | Docker |
| Orchestration | Kubernetes |
| Package Manager | Helm |
| Security | Trivy, npm audit |
| Monitoring | Prometheus |
| Visualization | Grafana |
| Backend | Node.js, Express.js |
| Frontend | React.js, Vite |
| Database | MongoDB |

---

## ✨ Key Features

- 🔄 Automated CI/CD Pipeline using Jenkins
- 🛡️ Security Scanning with Trivy & npm audit
- 🐳 Dockerized Microservices
- ☸️ Kubernetes Deployment with Helm
- 📊 Real-time Monitoring using Prometheus
- 📈 Grafana Dashboards & Analytics
- 🔥 Frontend & Backend Crash Simulation
- ♻️ Kubernetes Self-Healing & Auto Recovery
- 🚀 High Availability & Scalability

---

## 📸 Screenshots

### Jenkins Pipeline
![Jenkins](images/jenkins-pipeline.png)

### Prometheus Monitoring
![Prometheus](images/prometheus-dashboard.png)

### Grafana Dashboard
![Grafana](images/grafana-dashboard.png)

### Kubernetes Pods
![Pods](images/k8s-pods.png)

### Self-Healing Demonstration
![Self Healing](images/self-healing-demo.png)

---

## 🔄 DevSecOps Workflow

```mermaid
flowchart LR

A[Developer] --> B[GitHub Repository]

B --> C[Jenkins Pipeline]

C --> D[npm audit]

C --> E[Trivy Scan]

D --> F[Docker Build]

E --> F

F --> G[Helm Deployment]

G --> H[Kubernetes Cluster]

H --> I[Frontend Pod]

H --> J[Backend Pod]

I --> K[Prometheus]

J --> K

K --> L[Grafana Dashboard]
```

---

## 🛡️ Security Integration

✔ npm audit vulnerability detection

✔ Trivy image scanning

✔ Shift-Left Security

✔ Secure deployment validation

✔ Automated security reports

---

## 🔥 Self-Healing Demonstration

### Simulate Backend Failure

```bash
kubectl delete pod <backend-pod-name> -n clonecloud-main
```

### Watch Kubernetes Recovery

```bash
kubectl get pods -w
```

Result:

✅ Failed Pod Deleted

✅ New Pod Created Automatically

✅ Service Restored Without Downtime

---

## 👨‍💻 Team Members

- Shubham Verma
- Abhishek Sutar
- Madhura Patil
- Bhumika Nagarali

---

## ⭐ Support

If you found this project useful, please consider giving it a star ⭐
