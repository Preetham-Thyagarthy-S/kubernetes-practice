# Kubernetes Practice - Nginx Pod on Minikube

## Objective

Learn Kubernetes basics by deploying an Nginx Pod on a local Minikube cluster.

## Environment

* Ubuntu 24.04 (WSL)
* Minikube
* Kubernetes v1.35.1
* kubectl

## Steps Performed

1. Started Minikube cluster.

```bash
minikube start
```

2. Verified cluster status.

```bash
kubectl get nodes
```

3. Created an Nginx Pod using a YAML manifest.

```bash
kubectl create -f nginx-pod.yaml
```

4. Verified Pod status.

```bash
kubectl get pods -o wide
```

5. Connected to the Minikube node.

```bash
minikube ssh
```

6. Accessed the Nginx application using the Pod IP.

```bash
curl <POD_IP>
```

7. Verified application logs.

```bash
kubectl logs nginx
```

## Outcome

Successfully deployed and accessed an Nginx Pod in a local Kubernetes cluster and verified connectivity and logs.

## Deployment Practice

### Objective

Learn how Kubernetes Deployments manage Pods and automatically recover from Pod failures.

### Files

* `deployment.yaml` – Deployment manifest for Nginx

### Commands Used

```bash
kubectl create -f deployment.yaml

kubectl get deployments

kubectl get pods

kubectl delete pod <pod-name>

kubectl get pods -w
```

### What I Learned

* Created an Nginx Deployment.
* Verified that the Deployment created a Pod.
* Deleted the running Pod manually.
* Observed that the Deployment automatically created a new Pod.
* Learned that Deployments provide self-healing by maintaining the desired number of replicas.

### Expected Output

* Deployment status becomes **READY**.
* Pod status becomes **Running**.
* After deleting the Pod, Kubernetes automatically creates a replacement Pod.

### Key Concept

A Deployment continuously ensures that the desired number of Pods are running. If a Pod fails or is deleted, Kubernetes automatically creates a new Pod to maintain the application's availability.

