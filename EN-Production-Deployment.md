# 🚀 Production deployment

**🌐 Language:** [Español](Despliegue-Produccion) · English

This page **brings together in one place** all the recommendations scattered across the rest
of the Wiki, organised as a **checklist** you can follow top to bottom before making K8Dash
available to your team or to the Internet.

> 💡 **It does not replace the other pages:** every item links to the section where it is
> explained in detail. Use it as a deployment script and as a periodic review checklist.

> ⚠️ **The golden rule:** K8Dash inherits **exactly** the permissions of the `kubeconfig` or
> `ServiceAccount` it runs with. Whoever gets into the dashboard can do everything that RBAC
> allows. Protecting access **and** limiting permissions are complementary measures: you need
> both.

---

## 📋 Quick checklist

Copy this list and tick off each item. Details for every point are below.

### 🔐 Access and authentication

- [ ] **Authentication enabled** before exposing anything → [Authentication](EN-Authentication)
- [ ] **Long, random password** (well above the 6-character minimum) or, better, **OIDC** with
      email/group allow-lists → [Authentication](EN-Authentication)
- [ ] `K8DASH_SETUP_TOKEN` defined **during the initial deployment** → [Security](EN-Security)
- [ ] `K8DASH_SESSION_TTL` matching your internal policy (e.g. `8h`) → [Security](EN-Security)
- [ ] `K8DASH_AUTH_DISABLED` **unset** (or `false`) in production → [Configuration](EN-Configuration)

### 🌐 Exposure and network

- [ ] Dashboard served **always behind HTTPS** → [Ingress and TLS](EN-Ingress-Exposure)
- [ ] The Ingress forwards `X-Forwarded-Proto: https` to the backend → [Ingress and TLS](EN-Ingress-Exposure)
- [ ] Generous timeouts and **WebSocket support** on the Ingress → [Ingress and TLS](EN-Ingress-Exposure)
- [ ] `K8DASH_TRUSTED_PROXIES` pointing at your **actual Ingress network** → [Security](EN-Security)
- [ ] `K8DASH_CORS_ORIGINS` restricted to **your domain** → [Security](EN-Security)
- [ ] `NetworkPolicy` restricting who can reach the pod → [Deploy on Kubernetes](EN-Installation-Kubernetes)

### 🛡️ Server hardening

- [ ] `K8DASH_CSRF=on` (strict anti-CSRF protection) → [Security](EN-Security)
- [ ] Security headers left at their **default values** (CSP, HSTS, `X-Frame-Options`…) → [Security](EN-Security)
- [ ] `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` and `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` **disabled** → [Security](EN-Security)

### ☸️ Cluster and permissions

- [ ] **RBAC** of the `ServiceAccount` limited to what you actually need → [Deploy on Kubernetes](EN-Installation-Kubernetes)
- [ ] Write verbs (`create`/`update`/`patch`/`delete`) reviewed in the `ClusterRole` → [Deploy on Kubernetes](EN-Installation-Kubernetes)
- [ ] Hardened `Deployment`: rootless, read-only FS, no capabilities *(already in the manifest)* → [Deploy on Kubernetes](EN-Installation-Kubernetes)
- [ ] *(Optional)* [`metrics-server`](EN-Prerequisites) installed to see real CPU/memory

### 📦 Versioning and supply

- [ ] **Version pinned** to a semantic tag instead of `latest` → [Install with Docker](EN-Installation-Docker)
- [ ] Downloaded binary **verified with SHA-256** (if you are not using containers) → [Verify integrity](EN-Verify-Integrity)

### ✅ Post-deployment verification

- [ ] Startup log reviewed (`grep seguridad`) → [see below](#-verify-what-was-applied)
- [ ] Headers checked from outside with `curl -I` → [see below](#-verify-what-was-applied)
- [ ] Login tested from a **clean** browser (private window)
- [ ] Live logs and terminal tested (they validate the Ingress **WebSockets**)

---

## 1. 🔐 Access and authentication

**Enable authentication first.** While login is not configured, anyone with network access
could enable it with **their own** credentials and take over the dashboard.

| Recommendation | Why |
|----------------|-----|
| **Enable login** ([Authentication](EN-Authentication)) | Without it, anyone who reaches the port controls the cluster with the ServiceAccount's permissions. |
| **Define `K8DASH_SETUP_TOKEN`** | Shields the initial window where the dashboard still has no login. You can remove it once configured. |
| **Prefer OIDC** over username/password | Centralises account lifecycle (joiners/leavers) and enables **allow-lists** by email or group. |
| **Long password** if you use the local method | The 6-character minimum is a technical floor, not a recommendation. |
| **Tuned `K8DASH_SESSION_TTL`** | Sessions renew themselves while the dashboard is in use, so a value like `8h` means "8 h of **inactivity**", not of usage. |
| **Do not leave `K8DASH_AUTH_DISABLED` on** | It is an **emergency valve** to recover access: if left in place, the dashboard stays wide open. |

```bash
# Generate the initial setup token
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
export K8DASH_SESSION_TTL=8h
```

> 🧯 **Recovery plan:** if you lock yourself out (forgotten password, IdP down or brute-force
> lockout), start with `K8DASH_AUTH_DISABLED=1`, reconfigure access and **remove it again**.
> See [Configuration](EN-Configuration).

**Brute-force protection** (automatic, nothing to configure): 5 failures per IP block for
5 min, doubling up to 24 h, and 15 failures against the same account from any origin lock it
for up to 1 h. For the per-IP lockout to identify the client correctly, **declare your proxy**
(next point). Details in [Security](EN-Security).

👉 Full details: [Authentication](EN-Authentication) · [Security](EN-Security)

---

## 2. 🌐 Exposure: HTTPS, Ingress and proxies

**HTTPS is not optional in production:** the session cookie is only marked `Secure` when the
request arrives over HTTPS (directly or through a **trusted proxy** that sets
`X-Forwarded-Proto: https`).

| Recommendation | Why |
|----------------|-----|
| **TLS at the Ingress** (ideally with [cert-manager](https://cert-manager.io/)) | `Secure` cookie, effective HSTS and encrypted traffic. |
| **Forward `X-Forwarded-Proto: https`** | Without it, K8Dash believes the connection is HTTP and does not mark the cookie as `Secure`. |
| **Generous timeouts + WebSocket** on the Ingress | Live logs, events and the terminal use `/api/ws/...`. Without *Upgrade* you will see *"WebSocket connection failed"*. |
| **`K8DASH_TRUSTED_PROXIES` with your real network** | `X-Forwarded-*` headers can be forged by anyone; they are only accepted from declared networks. |
| **`K8DASH_CORS_ORIGINS` with your domain** | Prevents a third-party website from reading API responses in your users' browsers. |
| **`NetworkPolicy`** in front of the pod | Reduces who can even attempt to reach the dashboard. |

```bash
K8DASH_CORS_ORIGINS="https://dashboard.example.com"
K8DASH_TRUSTED_PROXIES="10.42.0.0/16"   # your Ingress network, not "all"
```

> ⚠️ **Avoid `K8DASH_TRUSTED_PROXIES=all`** in production: it would let an attacker change the
> declared IP on every attempt and **bypass the brute-force lockout**. Avoid `none` too if you
> **do** have a proxy in front: every attempt would appear to come from the same IP and the
> lockout would hit all users at once.

> 💡 Restricting CORS **does not affect the dashboard**: the SPA is served from the same origin
> as the API, so the restriction only limits third parties.

👉 Full details: [Ingress and TLS](EN-Ingress-Exposure) · [Security](EN-Security)

---

## 3. 🛡️ Server hardening

Security headers (CSP, `X-Frame-Options`, `X-Content-Type-Options`, `Referrer-Policy`,
`Permissions-Policy` and HSTS) ship **enabled by default** with safe values: in production the
recommendation is **not to touch them**.

| Variable | Recommended value | Note |
|----------|-------------------|------|
| `K8DASH_CSRF` | `on` | Requires the anti-CSRF token **always**, including programmatic clients. If you automate the API, read the token from the `k8dash_csrf` cookie and send it in `X-CSRF-Token`. |
| `K8DASH_CSP` | *(default)* | Only change it if you need to embed the dashboard into another tool. |
| `K8DASH_FRAME_OPTIONS` | `DENY` *(default)* | Use `SAMEORIGIN` only if you embed it in your internal portal. |
| `K8DASH_HSTS` | *(default)* | Only emitted over HTTPS, so it cannot lock you out in a TLS-less environment. |
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | *(unset)* | Would allow an OIDC issuer without TLS. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | *(unset)* | Would disable `id_token` signature verification. |

> ℹ️ The **port-forward proxy** (`/api/portforward/{id}/proxy/...`) is intentionally excluded
> from these headers and from the CSRF check: it serves third-party applications that our
> policy would break.

👉 Full details: [Security](EN-Security)

---

## 4. ☸️ Cluster permissions (RBAC)

The [`deploy/kubernetes.yaml`](EN-Installation-Kubernetes) manifest already applies the
**principle of least privilege** and deploys a hardened container (non-root, read-only FS, no
capabilities). Even so, **review the `ClusterRole` for your case**:

- If you do **not** want to allow editing Secrets or manifests, remove the matching
  `create`/`update`/`patch` verbs.
- If you do **not** want to allow deletions from the dashboard, remove `delete`.
- Remember that [built-in authentication](EN-Authentication) needs `create`/`update` on
  `secrets` **in the dashboard's own namespace** (for the `k8dash-auth` Secret).

> ⚠️ Features such as **port-forward**, the **exec terminal** and the **Helm** actions
> (rollback / uninstall) let you interact directly with workloads. Grant them only to trusted
> operators: they are governed by the ServiceAccount's RBAC.

👉 Full details: [Deploy on Kubernetes](EN-Installation-Kubernetes) · [Interactive actions](EN-Interactive-Actions)

---

## 5. 📦 Versioning and artifact verification

| Recommendation | Why |
|----------------|-----|
| **Pin the semantic tag** (`fermdez96/k8dash:1.36.17`) instead of `latest` | Reproducible deployments and controlled upgrades. |
| **Verify the binary's SHA-256** if you are not using containers | Guarantees the executable has not been tampered with or corrupted on download. |

```bash
# Kubernetes: pin the Deployment version
kubectl -n k8dash set image deployment/k8dash k8dash=fermdez96/k8dash:1.36.17

# Docker: pin the image version
docker pull fermdez96/k8dash:1.36.17
```

👉 Full details: [Install with Docker](EN-Installation-Docker) · [Verify integrity](EN-Verify-Integrity)

---

## 6. 🎛️ Recommended interface settings

These are per-browser preferences ([Dashboard settings](EN-Dashboard-Settings)), but in
production it is worth:

- Keeping **Confirm destructive actions** enabled: it asks for confirmation before deleting or
  restarting resources.
- Enabling **notifications** for Pods/Deployments/Nodes if the dashboard will be used as a
  monitoring panel.
- Enabling the **K8Dash updates** alert so you learn about new versions.

👉 Full details: [Dashboard settings](EN-Dashboard-Settings)

---

## 📄 Reference configuration

### Kubernetes (`env:` of the `Deployment`)

```yaml
env:
  - name: K8DASH_ADDR
    value: ":8080"
  # --- Recommended hardening in production ---
  - name: K8DASH_CORS_ORIGINS
    value: "https://dashboard.example.com"
  - name: K8DASH_TRUSTED_PROXIES
    value: "10.42.0.0/16"        # your Ingress network
  - name: K8DASH_CSRF
    value: "on"
  - name: K8DASH_SESSION_TTL
    value: "8h"
  # The initial setup token is best stored in a Secret:
  - name: K8DASH_SETUP_TOKEN
    valueFrom:
      secretKeyRef:
        name: k8dash-bootstrap
        key: setupToken
```

### Docker

```bash
docker run -d --name k8dash \
  --restart unless-stopped \
  -p 8080:8080 \
  -e K8DASH_CORS_ORIGINS="https://dashboard.example.com" \
  -e K8DASH_TRUSTED_PROXIES="172.18.0.0/16" \
  -e K8DASH_CSRF=on \
  -e K8DASH_SESSION_TTL=8h \
  fermdez96/k8dash:1.36.17
```

### Binary / systemd

```bash
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"
export K8DASH_TRUSTED_PROXIES="10.0.0.0/8"
export K8DASH_CSRF=on
export K8DASH_SESSION_TTL=8h
./k8dash
```

---

## 🔍 Verify what was applied

On startup, K8Dash **summarises its effective security policy** in the log:

```
[k8dash] seguridad: CORS origins=https://dashboard.example.com
[k8dash] seguridad: proxies de confianza=1 redes
[k8dash] seguridad: protección anti-CSRF estricta (todas las mutaciones)
[k8dash] seguridad: duración de sesión=8h0m0s (con renovación automática)
[k8dash] seguridad: token de configuración inicial ACTIVO (K8DASH_SETUP_TOKEN)
```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```

> ℹ️ Server log messages are emitted in Spanish (`seguridad` = *security*). Keep the Spanish
> keyword when grepping the logs.

Also check the headers **from outside**, exactly as a browser sees them:

```bash
curl -I https://dashboard.example.com/
```

You should see `strict-transport-security`, `content-security-policy`, `x-frame-options`,
`x-content-type-options: nosniff`, `referrer-policy` and `permissions-policy`.

### Final functional tests

1. **Login** from a private window: it must ask for credentials.
2. **Live logs** of a pod: validates that the Ingress forwards WebSockets.
3. **Interactive terminal**: validates WebSockets and long timeouts.
4. **Sign out all sessions** from *Settings → Security and access*: check that other browsers
   are logged out and yours is kept.

---

## 🔁 Periodic maintenance

- **Check for updates**: the dashboard's *Info* section automatically checks whether a newer
  version exists and shows the `CHANGELOG`.
- **Rotate credentials**: change the local password or rotate the OIDC *client secret*
  according to your policy.
- **Sign out all sessions** if you suspect a cookie has been stolen or someone left a session
  open on a shared machine.
- **Audit the RBAC** whenever your team's needs change.
- **Review this list** after every major K8Dash upgrade.

---

## Next step

- Harden the server in detail: [🛡️ Security](EN-Security).
- Configure login: [🔒 Authentication](EN-Authentication).
- Publish with a domain and TLS: [🌐 Ingress and TLS](EN-Ingress-Exposure).
- Something not working? [🩺 Troubleshooting](EN-Troubleshooting) · [❓ FAQ](EN-FAQ).
