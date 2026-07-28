# 🐳 Install with Docker

**🌐 Language:** [Español](Instalacion-Docker) · English

The **fastest and recommended** way to try K8Dash on your computer or on a server. The official
image is multi-architecture (`linux/amd64` + `linux/arm64`) and weighs about 15 MB.

- 📦 Official image: [`fermdez96/k8dash`](https://hub.docker.com/r/fermdez96/k8dash)

---

## Requirements

- [Docker](https://docs.docker.com/get-docker/) installed.
- A valid `kubeconfig` file (see [Prerequisites](EN-Prerequisites)).

---

## Step 1 - Pull the image

```bash
docker pull fermdez96/k8dash:latest
```

## Step 2 - Run the container

Mount your `kubeconfig` inside the container and tell K8Dash where to find it with the
`KUBECONFIG` variable:

**Linux / macOS:**

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

**Windows (PowerShell):**

```powershell
docker run --rm -p 8080:8080 `
  -v ${HOME}\.kube\config:/kube/config:ro `
  -e KUBECONFIG=/kube/config `
  fermdez96/k8dash:latest
```

## Step 3 - Open the dashboard

Open your browser at **http://localhost:8080**. 🎉

---

## Pinning a specific version

Besides `latest`, every release publishes its semantic tag (`vX.Y.Z`). Pinning the version in
production is good practice:

```bash
docker pull fermdez96/k8dash:1.36.17
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:1.36.17
```

> Check the list of available versions on
> [Docker Hub](https://hub.docker.com/r/fermdez96/k8dash/tags) or in the
> [GitHub Releases](https://github.com/FerMdez/K8Dash/releases).

---

## Running in the background (as a service)

To keep it running permanently and restart automatically:

```bash
docker run -d --name k8dash \
  --restart unless-stopped \
  -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

- View logs: `docker logs -f k8dash`
- Stop: `docker stop k8dash`
- Remove: `docker rm -f k8dash`

---

## docker-compose

If you prefer `docker compose`, create a `docker-compose.yml` file:

```yaml
services:
  k8dash:
    image: fermdez96/k8dash:latest
    container_name: k8dash
    restart: unless-stopped
    ports:
      - "8080:8080"
    environment:
      KUBECONFIG: /kube/config
    volumes:
      - ${HOME}/.kube/config:/kube/config:ro
```

And start it with:

```bash
docker compose up -d
```

---

## Important notes

> ⚠️ **Local cluster (kind/minikube):** if your API server is reachable via `127.0.0.1`, the
> container will not be able to reach it with the default network. On Linux add `--network host`
> (and remove `-p 8080:8080`). On Docker Desktop, use `host.docker.internal` in your kubeconfig.

> 🔒 If you are going to expose the dashboard beyond your own machine, enable
> [authentication](EN-Authentication) and serve it behind [HTTPS](EN-Ingress-Exposure).

> 🚀 For **production** use, follow the [Production deployment](EN-Production-Deployment)
> checklist: pin the version, harden the container with environment variables and publish it
> behind TLS.

---

## Next steps

- Customise the behaviour in [Configuration](EN-Configuration).
- Get it production-ready: [🚀 Production deployment](EN-Production-Deployment).
- Learn how to use it in the [Dashboard user guide](EN-Dashboard-Guide).
- Having trouble? See [Troubleshooting](EN-Troubleshooting).
