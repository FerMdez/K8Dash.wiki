# ✨ Features

**🌐 Language:** [Español](Caracteristicas) · English

K8Dash brings together, in a single lightweight binary, everything you need to observe and
operate your Kubernetes cluster from the browser.

---

## 📊 Cluster overview

- **Cluster summary** with metric cards (real CPU/memory via `metrics-server`), node and pod
  status, and a count of every workload.
- **Real-time trend charts**: a background collector accumulates a history of CPU, memory and
  pods, so the charts show data even if nobody had the dashboard open at startup.

## 🧭 Full resource visualisation

- **General:** Nodes and Events.
- **Workloads:** Pods, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, CronJobs and
  PodDisruptionBudgets.
- **Network:** Services, Ingresses, Endpoints, Gateways and GatewayClasses (Gateway API).
- **Configuration and storage:** ConfigMaps, Secrets, PersistentVolumes, PVCs, StorageClasses
  and HorizontalPodAutoscalers.
- **Access (RBAC):** ServiceAccounts, Roles, RoleBindings, ClusterRoles and ClusterRoleBindings.
- **Helm:** v3 releases installed in the cluster.

Every resource has an **enriched detail view** (side panel) with related events, related pods,
conditions and metrics.

## ⚡ Interactive actions

- **Pods:** view logs, open a terminal, delete.
- **Deployments/StatefulSets:** scale, restart (rolling restart), view aggregated logs, delete.
- **DaemonSets:** restart, delete.
- **ReplicaSets:** scale, delete and bulk *prune* of old ones.
- **Jobs:** delete. **CronJobs:** suspend/resume, trigger manually and delete.
- **Secrets:** edit values in real time.
- **Helm:** inspect values/manifest/notes/history, *rollback* and uninstall.

## 🔧 Built-in tools

- **YAML manifest editor** in real time for any resource (including CRDs), with optimistic
  concurrency control.
- **Real-time logs** over WebSocket, per pod or aggregated for a whole workload.
- **Interactive terminal** (`kubectl exec`) into each pod's container.
- **Built-in port forwarding** with an HTTP/WebSocket proxy and raw TCP tunnel, working even
  with several dashboard replicas behind a load balancer.
- **Contextual warnings:** recent *Warning* events are grouped per object and shown as badges
  in the tables.

## 🎨 User experience

- **Light/dark theme**, instant search/filtering, column sorting and auto-refresh every 10 s.
- **Internationalisation (i18n):** interface in **Spanish and English**, with a language picker.
- Global **namespace selector**.
- **Fully responsive design:** on mobile, tables turn into cards, the sidebar becomes a sliding
  panel and modals take over the screen.
- **Installable PWA** on Windows, macOS, Linux, Android and iOS.
- An **"Information"** section with automatic checks for new versions.

## 🔐 Security

- **Optional built-in authentication:** username/password (PBKDF2-HMAC-SHA256) —with optional
  **two-step verification (2FA)** via TOTP (Google/Microsoft Authenticator) and **backup
  codes**— or OIDC/OAuth2 with an external provider (verifying the `id_token` signature against
  the JWKS), brute-force protection **per IP and per account**, sessions with expiry and
  automatic renewal, and **global revocation** of all open sessions.
- **Configurable server hardening:** custom **CORS** policy (origins, methods and headers),
  **security headers** (CSP, `X-Frame-Options`, `nosniff`, HSTS, `Referrer-Policy`,
  `Permissions-Policy`), **trusted proxies** for the `X-Forwarded-*` headers and **anti-CSRF**
  protection on every write operation. See [Security](EN-Security).
- **Hardened container:** `distroless` image with no shell, running as a non-root user, with a
  read-only file system.
- K8Dash inherits **exactly** the permissions of the kubeconfig or ServiceAccount it runs with.

---

Want to see it in action? Follow the [Quick start](EN-Quick-Start) or read the
[Dashboard user guide](EN-Dashboard-Guide).
