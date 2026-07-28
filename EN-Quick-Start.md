# 🏁 Quick start

**🌐 Language:** [Español](Inicio-rapido) · English

This guide takes you from zero to **K8Dash up and running** in just a few minutes. Pick the
method that suits you best; every step is detailed on its own page.

---

## Option A - Docker (recommended for testing)

This is the fastest way to start the dashboard on your computer.

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

Open **http://localhost:8080** in your browser.

👉 Full guide: [Install with Docker](EN-Installation-Docker)

---

## Option B - Inside the Kubernetes cluster

Ideal to keep the dashboard permanently available in your cluster. A single manifest creates
everything you need (namespace, permissions, deployment and service).

```bash
kubectl apply -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Open **http://localhost:8080**.

👉 Full guide: [Deploy on Kubernetes](EN-Installation-Kubernetes)

---

## Option C - Binary (without Docker)

Download the executable from the [GitHub Releases](https://github.com/FerMdez/K8Dash/releases)
and run it pointing at your kubeconfig.

```bash
# Linux/macOS
export KUBECONFIG=~/.kube/config
./k8dash
```

Open **http://localhost:8080**.

👉 Full guide: [Run the binary](EN-Installation-Binary)

---

## What's next?

- Learn your way around the interface in the [Dashboard user guide](EN-Dashboard-Guide).
- Enable the [optional login](EN-Authentication) if you are going to expose the dashboard.
- Tune ports and options in [Configuration](EN-Configuration).
- Something not working? Check [Troubleshooting](EN-Troubleshooting).
