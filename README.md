# Go Application Deployment with HELM
This repository contains the Helm chart for packaging, deploying, and managing a Go Web Application on Kubernetes


## Prerequisites

Before running the deployment, ensure you have the following installed and configured:

* **Kubernetes Cluster** (Kind, Minikube, or EKS)
* **`kubectl` CLI** configured to access your cluster
* **Helm 3.x** installed
* **Docker** (Optional, if pulling images manually)

---

## Step 1: Fetch Container Image from Docker Hub

The deployment utilizes the public Go application image available on Docker Hub (`abhishekf5/go-web-app:v1`).

To pull and verify the image locally:

```bash
docker pull abhishekf5/go-web-app:v1

```

---

## Step 2: Create Helm Chart

Generate a new Helm chart structure from scratch:

```bash
helm create go-web-app

```

---

## Step 3: Validate & Lint Chart

Verify the chart structure for syntax errors and dry-run template rendering:

```bash
# Check syntax errors
helm lint ./go-web-app

# Render generated Kubernetes manifests locally
helm template ./go-web-app

```

---

## Step 4: Install Application

Deploy the Go application to the `go-dev` namespace:

```bash
helm install go-web-app ./go-web-app -n go-dev --create-namespace

```

---

## Step 5: Upgrade Deployment

Apply updates after modifying configurations in `values.yaml` (e.g., probes, replicas, or image tags):

```bash
helm upgrade go-web-app ./go-web-app -n go-dev

```

---

## Step 6: Package Chart

Compress the Helm chart folder into a versioned `.tgz` archive for distribution:

```bash
helm package ./go-web-app

```

---

##  Step 7: Uninstall Release

Completely purge and delete the application release from your cluster:

```bash
helm uninstall go-web-app -n go-dev

```

## Verification & Application Access

1. **Check Pod & Service Status:**
```bash
kubectl get pods,svc -n go-dev

```

2. **Access Application via Port-Forward:**
```bash
kubectl port-forward svc/go-web-app -n go-dev 8080:8080 --address=0.0.0.0

```

3. **Browser Access:**
Navigate to `http://localhost:8080/courses` (or `http://<your-ec2-ip>:8080/courses`) in your web browser.

<img width="1353" height="589" alt="image" src="https://github.com/user-attachments/assets/f2b723f4-9a24-4f66-b682-9606245d46a8" />
