# ✅ Prerequisites

**🌐 Language:** [Español](Requisitos-previos) · English

Before installing K8Dash, make sure you have the following. Requirements vary slightly
depending on the **installation method** you choose.

---

## 1. An accessible Kubernetes cluster

K8Dash needs to be able to talk to a Kubernetes cluster. It can be:

- A real cluster (on-premise or in the cloud: EKS, GKE, AKS, DigitalOcean, etc.).
- A local development cluster: [kind](https://kind.sigs.k8s.io/),
  [minikube](https://minikube.sigs.k8s.io/), [k3s](https://k3s.io/), Docker Desktop...

To check that you have access from your machine:

```bash
kubectl get nodes
```

If that command lists your nodes, you already have access to the cluster.

---

## 2. A valid `kubeconfig` (for Docker or the binary)

When you run K8Dash **outside** the cluster (with Docker or the binary), it needs a
`kubeconfig` file with the access credentials. It is usually located at:

- **Linux/macOS:** `~/.kube/config`
- **Windows:** `C:\Users\YourUser\.kube\config`

> ℹ️ If you run K8Dash **inside** the cluster (Kubernetes method), you do **not** need a
> kubeconfig: it automatically uses the pod identity (ServiceAccount).

---

## 3. Requirements per installation method

| Method | What you need |
|--------|---------------|
| 🐳 **Docker** | [Docker](https://docs.docker.com/get-docker/) installed and your `kubeconfig`. |
| ☸️ **Kubernetes** | `kubectl` configured with permissions to apply manifests (create namespace, RBAC, deployment). |
| 📦 **Binary** | Nothing special: it is a self-contained executable. Just your `kubeconfig`. |

---

## 4. (Optional but recommended) `metrics-server`

To see the **actual CPU and memory usage** of nodes and pods, your cluster must have
[`metrics-server`](https://github.com/kubernetes-sigs/metrics-server) installed.

Check whether you already have it:

```bash
kubectl get deployment metrics-server -n kube-system
```

If it is not installed, K8Dash **still works** perfectly: it simply will not display resource
usage metrics (no other functionality is affected).

Quick installation (if you have cluster administrator permissions):

```bash
kubectl apply -f https://github.com/kubernetes-sigs/metrics-server/releases/latest/download/components.yaml
```

> ⚠️ On local clusters (kind/minikube) you may need to add the `--kubelet-insecure-tls` flag to
> `metrics-server`. Check its official documentation.

---

## 5. A modern web browser

K8Dash is a web application. It works in any modern browser (Chrome, Edge, Firefox, Safari) on
both desktop and mobile, and it can be **installed as a PWA**.

---

Once you meet the requirements for your method, continue with the matching guide:
[Docker](EN-Installation-Docker) - [Kubernetes](EN-Installation-Kubernetes) - [Binary](EN-Installation-Binary).
