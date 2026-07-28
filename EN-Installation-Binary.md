# 📦 Running the binary

**🌐 Language:** [Español](Instalacion-Binario) · English

If you would rather not use Docker, you can run K8Dash directly as a **self-contained binary**.
It has no external dependencies: the frontend is embedded inside the executable itself.

Three Linux binaries are published with every release:

- `k8dash` - generic (default architecture).
- `k8dash-amd64` - for 64-bit Intel/AMD processors.
- `k8dash-arm64` - for 64-bit ARM processors (Raspberry Pi, Apple Silicon on Linux, etc.).

---

## Step 1 - Download the binary

Download it from the *assets* of the latest
[GitHub Release](https://github.com/FerMdez/K8Dash/releases):

```bash
# Example for linux/amd64 (adjust the version and architecture you need)
curl -LO https://github.com/FerMdez/K8Dash/releases/latest/download/k8dash-amd64
curl -LO https://github.com/FerMdez/K8Dash/releases/latest/download/SHA256SUMS.txt
```

## Step 2 - Verify the integrity (recommended)

Check that the downloaded binary has not been tampered with before running it:

```bash
sha256sum --ignore-missing -c SHA256SUMS.txt
# Expected output:  k8dash-amd64: OK
```

👉 Detailed instructions for Linux, macOS and Windows in
[Verify the binary integrity](EN-Verify-Integrity).

## Step 3 - Grant execute permissions

```bash
chmod +x k8dash-amd64
```

## Step 4 - Run it

K8Dash reads the access configuration from the **`KUBECONFIG`** environment variable:

**Linux / macOS:**

```bash
export KUBECONFIG=~/.kube/config
./k8dash-amd64
```

**Windows (PowerShell):**

```powershell
$env:KUBECONFIG = "C:\Users\YourUser\.kube\config"
.\k8dash.exe
```

## Step 5 - Open the dashboard

Open your browser at **http://localhost:8080**. 🎉

> If `KUBECONFIG` is not set, K8Dash tries to use the *in-cluster* configuration (when running
> inside a pod) and, as a last resort, `~/.kube/config`.

---

## Changing the listening port

By default it listens on port `8080`. You can change it with `K8DASH_ADDR`:

```bash
export K8DASH_ADDR=":9090"
./k8dash-amd64
```

See all the options in [Configuration](EN-Configuration).

---

## Running as a service (systemd, Linux)

To keep it running permanently, create a systemd service at
`/etc/systemd/system/k8dash.service`:

```ini
[Unit]
Description=K8Dash - Kubernetes dashboard
After=network.target

[Service]
ExecStart=/opt/k8dash/k8dash-amd64
Environment=KUBECONFIG=/etc/k8dash/kubeconfig
Environment=K8DASH_ADDR=:8080
Restart=on-failure
User=k8dash

[Install]
WantedBy=multi-user.target
```

Then:

```bash
sudo systemctl daemon-reload
sudo systemctl enable --now k8dash
sudo systemctl status k8dash
```

---

## Rebuilding the image from the public repository (optional)

The public repository includes a `Dockerfile` that builds an image from the pre-compiled
binary, with no need for the source code:

```bash
git clone https://github.com/FerMdez/K8Dash.git
cd K8Dash

docker build -t k8dash:local .
# Or for a specific architecture:
docker build --build-arg BIN=k8dash-amd64 -t k8dash:amd64 .
docker build --build-arg BIN=k8dash-arm64 -t k8dash:arm64 .
```

---

## Next steps

- Tune the options in [Configuration](EN-Configuration).
- Get it production-ready: [🚀 Production deployment](EN-Production-Deployment).
- Learn how to use it in the [Dashboard user guide](EN-Dashboard-Guide).
