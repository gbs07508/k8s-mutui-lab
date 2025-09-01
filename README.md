# Kubernetes E-commerce Microservices Laboratory

🚀 **Welcome to the Kubernetes Hands-On Laboratory!**

This comprehensive lab builds upon your Docker experience to teach fundamental Kubernetes concepts through a practical e-commerce microservices deployment.

## 📋 Lab Overview

**Duration:** 3-4 hours  
**Difficulty:** Intermediate to Advanced  
**Prerequisites:** Docker experience, basic command line knowledge  
**Target:** Developer teams transitioning to Kubernetes  

## 🎯 Learning Objectives

By the end of this lab, you will understand and have hands-on experience with:

- ✅ **Kubernetes Architecture** - Master/Worker nodes, control plane  
- ✅ **Pods** - Basic execution units and lifecycle management  
- ✅ **ReplicaSets** - Replica management and self-healing  
- ✅ **Deployments** - Application lifecycle and rolling updates  
- ✅ **ConfigMaps** - External configuration management  
- ✅ **Services** - Service discovery and load balancing  
- ✅ **PersistentVolumes** - Data persistence in Kubernetes  
- ✅ **Troubleshooting** - Debugging and problem-solving skills  

## 🏗️ Application Architecture

We'll deploy a complete e-commerce microservices application:

```
┌─────────────────┐    ┌─────────────────┐    ┌─────────────────┐
│   React App     │    │  Spring Boot    │    │   PostgreSQL    │
│   (Frontend)    │◄──►│     (API)       │◄──►│   (Database)    │
│   Port: 3000    │    │   Port: 8080    │    │   Port: 5432    │
└─────────────────┘    └─────────────────┘    └─────────────────┘
```

## 📚 Lab Modules

### 🔧 Setup & Preparation
- **[00 - Lab Overview](./00-lab-overview.md)** - Detailed introduction and setup  
- **[01 - Minikube Setup](./01-minikube-setup.md)** - Local Kubernetes cluster installation  
- **[02 - Docker to K8s](./02-docker-to-k8s.md)** - Preparing Docker images for Kubernetes  

### 🎯 Core Kubernetes Concepts
- **[03 - Basic Resources](./03-basic-resources.md)** - Namespaces, ConfigMaps, and fundamentals  
- **[04 - Database Deployment](./04-database-deployment.md)** - PostgreSQL with persistent storage  
- **[05 - Backend Deployment](./05-backend-deployment.md)** - Spring Boot API deployment  
- **[06 - Frontend Deployment](./06-frontend-deployment.md)** - React application deployment  

### 🚀 Advanced Operations
- **[07 - Service Discovery](./07-service-discovery.md)** - Inter-service communication  
- **[08 - Scaling & Updates](./08-scaling-updates.md)** - Scaling and rolling deployments  
- **[09 - Troubleshooting](./09-troubleshooting.md)** - Debugging and common issues  
- **[10 - Bonus Challenges](./10-bonus-challenges.md)** - Advanced topics and extensions  

## 📁 Repository Structure

```
k8s-mutui-lab/
├── README.md                           # This file
├── 00-lab-overview.md                  # Detailed lab introduction
├── 01-minikube-setup.md               # Minikube installation guide
├── 02-docker-to-k8s.md               # Docker to Kubernetes transition
├── 03-basic-resources.md              # Basic K8s resources
├── 04-database-deployment.md          # Database deployment
├── 05-backend-deployment.md           # Backend service deployment
├── 06-frontend-deployment.md          # Frontend deployment
├── 07-service-discovery.md            # Service communication
├── 08-scaling-updates.md              # Scaling and updates
├── 09-troubleshooting.md              # Debugging guide
├── 10-bonus-challenges.md             # Advanced challenges
├── k8s-manifests/                     # Kubernetes YAML files
│   ├── configs/                       # Configuration files
│   ├── database/                      # Database manifests
│   ├── backend/                       # Backend service manifests
│   └── frontend/                      # Frontend manifests
├── scripts/                           # Automation scripts
│   ├── setup-minikube.sh             # Minikube setup automation
│   ├── apply-manifests.sh            # Deployment automation
│   └── cleanup.sh                     # Environment cleanup
└── docs/                              # Additional documentation
    ├── concepts-guide.md              # Kubernetes concepts reference
    ├── troubleshooting-guide.md       # Common issues and solutions
    └── commands-reference.md          # Useful kubectl commands
```

## 🚀 Quick Start

1. **Clone this repository:**
   ```bash
   git clone https://github.com/gbs07508/k8s-mutui-lab.git
   cd k8s-mutui-lab
   ```

2. **Start with the lab overview:**
   ```bash
   # Read the detailed introduction
   open 00-lab-overview.md
   ```

3. **Follow the modules in order:**
   - Each module builds on the previous one
   - Complete all exercises before moving to the next module
   - Use the provided scripts for automation when ready

## 🛠️ Prerequisites

Before starting this lab, ensure you have:

- ✅ **Docker Desktop** installed and running
- ✅ **Basic command line** experience (bash/zsh/cmd)
- ✅ **Text editor** (VS Code recommended)
- ✅ **Web browser** for testing applications
- ✅ **Administrative privileges** for software installation

## 🎯 AI Learning Assistant

Throughout this lab, you'll find **AI prompts** like this:

> 🤖 **AI Prompt:** "Explain what a Kubernetes pod is and how it differs from a Docker container"

Use these prompts with your favorite AI assistant (ChatGPT, Claude, etc.) to deepen your understanding of concepts as you learn.

## 📞 Getting Help

- **Stuck on a concept?** Check the [concepts guide](./docs/concepts-guide.md)
- **Technical issues?** See the [troubleshooting guide](./docs/troubleshooting-guide.md)
- **Need commands?** Reference the [commands guide](./docs/commands-reference.md)
- **Want to go deeper?** Try the [bonus challenges](./10-bonus-challenges.md)

## 🏆 Lab Completion

Upon completing this lab, you'll have:

1. ✅ A working Kubernetes cluster (minikube)
2. ✅ A deployed e-commerce application with 3 microservices
3. ✅ Hands-on experience with core Kubernetes concepts
4. ✅ Troubleshooting and debugging skills
5. ✅ Knowledge of Kubernetes best practices
6. ✅ Confidence to work with Kubernetes in your projects

## 🎉 Ready to Begin?

**Start your Kubernetes journey here:** **[📖 00 - Lab Overview](./00-lab-overview.md)**

---

**Happy Learning!** 🚀

*Created for developer team training - September 1, 2025*