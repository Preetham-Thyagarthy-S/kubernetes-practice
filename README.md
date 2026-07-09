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

