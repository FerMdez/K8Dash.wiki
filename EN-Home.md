# ⎈ K8Dash - Wiki

**🌐 Language:** [Español](Home) · English

[![Sponsor](https://img.shields.io/badge/Sponsor-FerMdez-EA4AAA?logo=githubsponsors&logoColor=white)](https://github.com/sponsors/FerMdez)

Welcome to the official **K8Dash** Wiki, a **modern, fast and lightweight** web dashboard
for Kubernetes clusters: an alternative to the official *Kubernetes Dashboard* with an
improved interface, real-time metrics and a single binary with no external dependencies.

This Wiki is aimed at **any end user** who wants to **install, configure and use** K8Dash
from scratch. It contains no details about the source code or the internal development of
the application.

> ℹ️ This Wiki is generated and published **automatically** with every new release, so it is
> always in sync with the latest version of K8Dash.

> 📚 **Prefer a nicer reading experience?** The same content is available as a browsable
> website, with a sidebar index and page navigation:
> **[k8dash.fermdez.net/docs/en](https://k8dash.fermdez.net/docs/en/)**
> (ES: **[k8dash.fermdez.net/docs/es](https://k8dash.fermdez.net/docs/es/)**).

---

## 🚀 Get started in 1 minute

If you just want to try K8Dash as quickly as possible with Docker:

```bash
docker run --rm -p 8080:8080 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  fermdez96/k8dash:latest
```

Open your browser at **http://localhost:8080**. That's it!

For every other scenario (Kubernetes, binary, authentication, etc.), follow the guides below.

---

## 📚 Wiki contents

### Getting started
- 🏁 [Quick start](EN-Quick-Start) - the fastest way to get K8Dash up and running.
- ✨ [Features](EN-Features) - everything K8Dash can do.
- ✅ [Prerequisites](EN-Prerequisites) - what you need before installing.

### Installation methods (step by step)
- 🐳 [Install with Docker](EN-Installation-Docker) - the recommended option for testing and desktop use.
- ☸️ [Deploy on Kubernetes](EN-Installation-Kubernetes) - run K8Dash inside the cluster.
- 📦 [Run the binary](EN-Installation-Binary) - without Docker, using the executable directly.
- 🔐 [Verify the binary integrity](EN-Verify-Integrity) - check the SHA-256 checksum.

### Configuration and security
- 🎛️ [Dashboard settings](EN-Dashboard-Settings) - interface options (theme, language, notifications...).
- ⚙️ [Configuration (environment variables)](EN-Configuration) - ports, kubeconfig, namespaces...
- 🔒 [Authentication (optional login)](EN-Authentication) - username/password or OIDC/OAuth2, with per-provider examples.
- 🛡️ [Security](EN-Security) - CORS, security headers, trusted proxies, anti-CSRF and session lifetimes.
- 🌐 [Exposure with Ingress and TLS](EN-Ingress-Exposure) - publish the dashboard over HTTPS.
- 🚀 **[Production deployment](EN-Production-Deployment)** - a **checklist** summarising every recommendation in the Wiki.

### Using the dashboard
- 🖥️ [Dashboard user guide](EN-Dashboard-Guide) - a complete tour of every section.
- 🧩 [Interactive actions](EN-Interactive-Actions) - scale, restart, logs, terminal, port-forward...

### Help
- 🩺 [Troubleshooting](EN-Troubleshooting) - common errors and how to fix them.
- ❓ [Frequently asked questions (FAQ)](EN-FAQ) - common doubts.

---

## 💖 Support the project

K8Dash is a **free** project that I develop and maintain in my spare time. If you find it
useful and would like to help it keep evolving (new features, fixes and documentation), you
can do so through **GitHub Sponsors**:

[![Sponsor on GitHub](https://img.shields.io/badge/💖%20Sponsor%20on%20GitHub-FerMdez-EA4AAA?style=for-the-badge&logo=githubsponsors&logoColor=white)](https://github.com/sponsors/FerMdez)

Every contribution, however small, is greatly appreciated!

---

## 📝 License

Creative Commons Attribution-NonCommercial-ShareAlike (CC BY-NC-SA).

## ©️ Author

[Fernando Méndez Torrubiano](https://fermdez.net/)
