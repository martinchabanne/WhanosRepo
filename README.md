# 🌀 Whanos – Automatic Deployment Infrastructure

## 🚀 Description

**Whanos** is a DevOps infrastructure designed to **automatically deploy an application** into a **Kubernetes cluster** each time a **push is made to a Git repository**.  
The system automatically detects the application’s technology, builds an appropriate Docker image, pushes it to a registry, and then deploys the application to the cluster.

This project combines four main tools:

- 🐳 **Docker** → Containerization  
- ⚙️ **Jenkins** → Automation and CI/CD  
- ☸️ **Kubernetes** → Orchestration and deployment  
- 💾 *(Optional)* **Docker Registry** → Image storage  
