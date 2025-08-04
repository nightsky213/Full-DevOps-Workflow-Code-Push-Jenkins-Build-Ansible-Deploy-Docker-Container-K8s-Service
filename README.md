# Ansible Cluster in Docker & Kubernetes

This project sets up an Ansible Master and two Nodes manually **without using any pre-created images**, both in Docker and Kubernetes environments.

## 🔧 Part 1: Docker-based Ansible Cluster

### Setup Instructions

1. **Build the Image**

```bash
docker build -t ansible-node -f Dockerfile .
```

2. **Run the Containers**

```bash
docker run -dit --name master --hostname master ansible-node
docker run -dit --name node1 --hostname node1 ansible-node
docker run -dit --name node2 --hostname node2 ansible-node
```

3. **Setup Networking**

```bash
docker network create ansible-net
docker network connect ansible-net master
docker network connect ansible-net node1
docker network connect ansible-net node2
```

4. **Configure SSH from Master**

```bash
ssh-keygen -t rsa -f ~/.ssh/id_rsa -q -N ""
ssh-copy-id ansible@node1
ssh-copy-id ansible@node2
```

5. **Test Ansible**

```bash
ansible all -i inventory.ini -m ping
```

---

## ☸️ Part 2: Kubernetes-based Ansible Cluster

### Steps

1. **Build and Push Docker Image**

```bash
docker build -t custom-ansible-node .
docker tag custom-ansible-node yourdockerhub/custom-ansible-node
docker push yourdockerhub/custom-ansible-node
```

Or, for Minikube:

```bash
minikube image load custom-ansible-node
```

2. **Apply Kubernetes YAMLs**

```bash
kubectl apply -f k8s/namespace.yaml
kubectl apply -f k8s/master.yaml
kubectl apply -f k8s/node1.yaml
kubectl apply -f k8s/node2.yaml
```

3. **Configure SSH inside Pods**

- SSH from `master` pod into `node1` and `node2` using pod IPs.

---

## 🧾 Files Included

- `Dockerfile`
- `inventory.ini` (example Ansible inventory)
- Kubernetes YAMLs inside `k8s/` folder