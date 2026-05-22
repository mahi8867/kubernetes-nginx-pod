# Kubernetes Nginx Pod Deployment

This is a simple Kubernetes project to deploy an Nginx Pod using a YAML configuration file.

## 🚀 Project Overview

This project demonstrates:
- Kubernetes Pod creation
- Nginx container deployment
- YAML configuration usage
- Basic Kubernetes commands

## 📁 Project Files

- `nginx-pod.yaml` → Kubernetes Pod configuration file

## ⚙️ Technologies Used

- Kubernetes
- Docker
- Nginx
- YAML

## 📜 Pod Configuration

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-pod
spec:
  containers:
  - name: nginx-container
    image: nginx
    ports:
    - containerPort: 80
```

## ▶️ Deploy the Pod

Run the following command:

```bash
kubectl apply -f nginx-pod.yaml
```

## 🔍 Verify Pod Status

```bash
kubectl get pods
```

## 📄 Describe Pod

```bash
kubectl describe pod nginx-pod
```

## 🗑️ Delete Pod

```bash
kubectl delete pod nginx-pod
```

## 👨‍💻 Author

Mahesh Bannur

- LinkedIn: https://linkedin.com/in/mahesh-bannur
- GitHub: https://github.com/mahi8867
