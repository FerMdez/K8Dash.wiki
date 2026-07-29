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

**If you use OIDC:**

- [ ] Grant types **`Code` + `Refresh Token`** enabled in the IdP (everything else **disabled**) → [Authentication](EN-Authentication)
- [ ] `K8DASH_OIDC_REFRESH_TTL` matching your access policy (e.g. `72h`) → [Security](EN-Security)
- [ ] `refresh_token` lifetime reviewed **in the IdP** (usually 24h by default) → [Authentication](EN-Authentication)
- [ ] Decided whether to keep **silent SSO** (`K8DASH_OIDC_SILENT_LOGIN`) on shared machines → [Security](EN-Security)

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

### If you use OIDC: sessions, renewal and grant types

With an external IdP there are **two clocks** at play, and it pays to understand how they
combine:

| Clock | Variable | What it controls |
|-------|----------|------------------|
| **Dashboard session** | `K8DASH_SESSION_TTL` (`12h`) | Lifetime of the cookie that travels on **every request**. This is the exposure window if that cookie were stolen. |
| **IdP renewal** | `K8DASH_OIDC_REFRESH_TTL` (`168h`) | How long a user may stay **away** before having to authenticate at the provider again. |

| Recommendation | Why |
|----------------|-----|
| **Enable `Refresh Token` in the IdP** (alongside `Code`) | Without that grant the session **cannot renew itself** and users get the provider screen back as soon as it expires. |
| **Disable the remaining grant types** in the IdP | K8Dash only uses `authorization_code` and `refresh_token`. Implicit, Password and Client Credentials widen the attack surface for no benefit. |
| **Short `K8DASH_SESSION_TTL` + long `K8DASH_OIDC_REFRESH_TTL`** | Narrows the window in which a stolen cookie is useful **without** hurting convenience: renewal **re-validates the identity against the IdP** (signature, allow-lists), so a disabled account loses access quickly. |
| **Review the `refresh_token` lifetime in the IdP** | The provider wins: if its value is lower than `K8DASH_OIDC_REFRESH_TTL`, that is the one that applies (most identity providers defaults to 24h; Keycloak depends on *SSO Session Idle*). |
| **Consider `K8DASH_OIDC_SILENT_LOGIN`** | Silent SSO is convenient, but on **shared machines** it may sign users straight back in if an IdP session is still open. Set it to `0` if your environment requires it (an explicit sign-out already disables it). |
| **Turn everything off in critical environments** | `K8DASH_OIDC_REFRESH=0` and `K8DASH_OIDC_SILENT_LOGIN=0` force an **explicit authentication** at the IdP every time the session expires. |

```bash
# Recommended balance: short-lived cookie, multi-day renewal window
export K8DASH_SESSION_TTL=8h
export K8DASH_OIDC_REFRESH_TTL=72h
```

> 🔐 The `refresh_token` is stored in the `k8dash_oidc_rt` cookie, **encrypted with
> AES-256-GCM** and marked `HttpOnly` (unreadable from JavaScript). It is **bound to the issuer
> and Client ID** it was obtained with, and *Close all sessions* invalidates it too. Full
> security model in [Security](EN-Security).

**Brute-force protection** (automatic, nothing to configure): 5 failures per IP block for
5 min, doubling up to 24h, and 15 failures against the same account from any origin lock it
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
| `K8DASH_OIDC_REFRESH` | *(default: `true`)* | Background session renewal. Leave it on unless your policy demands explicit re-authentication. |
| `K8DASH_OIDC_REFRESH_TTL` | `72h` *(or your policy)* | Maximum time **away** from the dashboard. Avoid `0` (no local limit) in production: you would delegate expiry entirely to the IdP. |
| `K8DASH_OIDC_SILENT_LOGIN` | *(default: `true`)* | Set it to `0` on shared machines, or if you prefer users to confirm access every time. |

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
  # --- Only if you use OIDC login ---
  - name: K8DASH_OIDC_REFRESH_TTL
    value: "72h"               # max time away before returning to the IdP
  # - name: K8DASH_OIDC_SILENT_LOGIN
  #   value: "0"               # uncomment on shared machines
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
  -e K8DASH_OIDC_REFRESH_TTL=72h \
  fermdez96/k8dash:1.36.17
```

### Binary / systemd

```bash
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"
export K8DASH_TRUSTED_PROXIES="10.0.0.0/8"
export K8DASH_CSRF=on
export K8DASH_SESSION_TTL=8h
export K8DASH_OIDC_REFRESH_TTL=72h   # only if you use OIDC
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
[k8dash] seguridad: renovación OIDC en segundo plano ACTIVA (vida del refresh_token=72h0m0s)
[k8dash] seguridad: reintento SSO silencioso OIDC (prompt=none) ACTIVO
```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```

> ℹ️ Server log messages are emitted in Spanish (`seguridad` = *security*). Keep the Spanish
> keyword when grepping the logs.

> 🔎 **With OIDC, also check the log after the first sign-in.** If you see
> *"el proveedor no devolvió refresh_token"* [the provider did not return a refresh_token], the
> **`Refresh Token`** grant is missing in your IdP application and the session **will not renew
> itself**:
>
> ```bash
> kubectl -n k8dash logs deploy/k8dash | grep "auth/oidc"
> ```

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
5. *(With OIDC)* **Session renewal**: delete the `k8dash_session` cookie from the browser dev
   tools and reload. You must **get straight in**, without seeing the provider screen — that
   confirms the `refresh_token` is working.
6. *(With OIDC)* **Sign out**: after clicking *Sign out* the login screen must appear and
   **not** log you straight back in, even if you are still authenticated at the IdP.
7. *(With OIDC)* **Close all sessions**: with a second browser signed in, run the action from
   the first one. The second must land on the sign-in screen and, when clicking the provider
   button, **the IdP must ask for credentials again** (not sign in directly). This is the check
   that revocation is effective.

---

## 🔁 Periodic maintenance

- **Check for updates**: the dashboard's *Info* section automatically checks whether a newer
  version exists and shows the `CHANGELOG`.
- **Rotate credentials**: change the local password or rotate the OIDC *client secret*
  according to your policy.
- **Sign out all sessions** if you suspect a cookie has been stolen or someone left a session
  open on a shared machine. It also invalidates the OIDC `refresh_token`s and **forces every
  browser to sign in manually** (silent access stays blocked until the user authenticates
  explicitly), so it really does lock everyone out.
- **Handle leavers**: with OIDC it is enough to disable the account (or remove it from the
  allowed group) in the IdP; the identity is **re-validated on every renewal**, so access is
  lost without touching the dashboard.
- **Audit the RBAC** whenever your team's needs change.
- **Review this list** after every major K8Dash upgrade.

---

## Next step

- Harden the server in detail: [🛡️ Security](EN-Security).
- Configure login: [🔒 Authentication](EN-Authentication).
- Publish with a domain and TLS: [🌐 Ingress and TLS](EN-Ingress-Exposure).
- Something not working? [🩺 Troubleshooting](EN-Troubleshooting) · [❓ FAQ](EN-FAQ).
