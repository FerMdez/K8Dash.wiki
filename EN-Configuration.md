# ⚙️ Configuration (environment variables)

**🌐 Language:** [Español](Configuracion) · English

K8Dash is configured at **startup** through **environment variables**. It needs no configuration
file at all: every startup setting is controlled with the variables on this page.

> 🎛️ **Interface** preferences (theme, language, notifications, refresh...) and the **login**
> are not set here, but inside the application itself. See
> [Dashboard settings](EN-Dashboard-Settings) and [Authentication](EN-Authentication).

---

## Available variables

### General

| Variable | Default | Description |
|----------|---------|-------------|
| `KUBECONFIG` | - | Path(s) to the `kubeconfig`. Accepts several paths separated by `;` (Windows) or `:` (Linux/macOS). |
| `K8DASH_ADDR` | `:8080` | Listening address and port of the HTTP server. |
| `K8DASH_NAMESPACE` | *(auto-detected)* | Namespace where the `k8dash-auth` authentication Secret is persisted. In-cluster it is detected from the ServiceAccount. |
| `K8DASH_AUTH_DISABLED` | `false` | If `true`/`1`, it **disables authentication**, ignoring the persisted configuration. A recovery mechanism if the administrator gets locked out. |

### Security

These variables let you harden the server. They are explained in detail in
[🛡️ Security](EN-Security).

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_CORS_ORIGINS` | `*` | Allowed origins (`Access-Control-Allow-Origin`). `*` or a comma-separated list. |
| `K8DASH_CORS_METHODS` | `GET, POST, PUT, DELETE, OPTIONS` | Allowed methods (`Access-Control-Allow-Methods`). |
| `K8DASH_CORS_HEADERS` | `Content-Type, Authorization` | Allowed headers (`Access-Control-Allow-Headers`). |
| `K8DASH_CORS_CREDENTIALS` | `false` | Adds `Access-Control-Allow-Credentials: true`. Requires an explicit list of origins. |
| `K8DASH_CORS_MAX_AGE` | - | Seconds the *preflight* is cached (`Access-Control-Max-Age`). |
| `K8DASH_CSP` | *(strict policy)* | `Content-Security-Policy`. `off` to disable it. |
| `K8DASH_FRAME_OPTIONS` | `DENY` | `X-Frame-Options` (anti-clickjacking). |
| `K8DASH_HSTS` | `max-age=31536000; includeSubDomains` | `Strict-Transport-Security` (only emitted over HTTPS). |
| `K8DASH_REFERRER_POLICY` | `same-origin` | `Referrer-Policy`. |
| `K8DASH_PERMISSIONS_POLICY` | *(camera/mic/geo off)* | `Permissions-Policy`. |
| `K8DASH_TRUSTED_PROXIES` | *(loopback + private networks)* | Networks whose `X-Forwarded-*` headers are accepted. Accepts `all`, `none` or a list of CIDRs/IPs. |
| `K8DASH_CSRF` | `auto` | Anti-CSRF protection: `auto` (browsers only), `on` (always) or `off`. |
| `K8DASH_SESSION_TTL` | `12h` | Session lifetime with automatic renewal. `0` = no expiry. |
| `K8DASH_SETUP_TOKEN` | - | If set, the first authentication setup requires this token. |
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | `false` | Allows an OIDC *issuer* without TLS. Not recommended. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | `false` | Disables verification of the `id_token` signature. Not recommended. |
| `K8DASH_OIDC_REFRESH` | `true` | Background OIDC session renewal using the `refresh_token`. Prevents the provider screen from reappearing when the session expires. |
| `K8DASH_OIDC_REFRESH_TTL` | `168h` (7 days) | How long the `refresh_token` is kept: the maximum time you may stay **away** before going through the IdP again. `0` = no local limit. |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Silent SSO retry (`prompt=none`) before showing the sign-in screen. |

> ✅ **When upgrading from an earlier version you do not have to change anything**: the default
> values reproduce the previous behaviour except where that would pose a direct risk.

---

## `KUBECONFIG` - how it connects to the cluster

This is the most important variable when you run K8Dash **outside** the cluster (Docker or
binary). It tells K8Dash where the Kubernetes access credentials file is.

**Linux/macOS:**

```bash
export KUBECONFIG=~/.kube/config
```

**Several kubeconfigs at once** (they are merged):

```bash
# Linux/macOS  (separator ":")
export KUBECONFIG=~/.kube/config:~/.kube/other-cluster

# Windows      (separator ";")
$env:KUBECONFIG = "C:\Users\You\.kube\config;C:\Users\You\.kube\other"
```

> **Resolution order if you do not set `KUBECONFIG`:**
> 1. *In-cluster* configuration (when K8Dash runs inside a pod).
> 2. `~/.kube/config` as a last resort.

---

## `K8DASH_ADDR` - listening port and address

Change the default port (`8080`):

```bash
export K8DASH_ADDR=":9090"          # listen on every interface, port 9090
export K8DASH_ADDR="127.0.0.1:8080" # listen on localhost only
```

With Docker, remember to map the matching port with `-p`.

---

## `K8DASH_NAMESPACE` - where the login configuration is stored

When you enable the [built-in authentication](EN-Authentication), K8Dash stores its
configuration in a Kubernetes Secret called `k8dash-auth`. This variable tells it in which
namespace to create it.

- **Inside the cluster:** it is auto-detected from the pod's ServiceAccount.
- **Outside the cluster:** if not set, the default namespace of your kubeconfig is used.

---

## `K8DASH_AUTH_DISABLED` - disabling the login (recovery)

This is an **emergency mechanism**. If you enabled authentication and got locked out (e.g. you
forgot the password or the IdP is failing), start K8Dash with:

```bash
export K8DASH_AUTH_DISABLED=1
```

The dashboard will be reachable again **without login**, ignoring the persisted configuration,
so that you can reconfigure access. Set it back to `false` when you are done.

---

## Security variables (summary)

These variables let you harden the dashboard. **They are not mandatory**: if you set none,
K8Dash behaves as in earlier versions.

```bash
# Restrict which websites can call the API (recommended in production)
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"

# Declare your Ingress network so that the X-Forwarded-* headers are honoured
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"

# Always require the anti-CSRF token on write operations
export K8DASH_CSRF=on

# Close sessions after 8 h of inactivity (they renew themselves while in use)
export K8DASH_SESSION_TTL=8h

# Protect the initial login setup
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

👉 A full explanation of each one, with examples and use cases, in [🛡️ Security](EN-Security).

🚀 To see **all** these variables in context, together with the rest of the recommendations
(HTTPS, RBAC, `NetworkPolicy`, versioning and post-deployment verification), see
[**Production deployment**](EN-Production-Deployment).

---

## Examples per installation method

**Docker:**

```bash
docker run --rm -p 9090:9090 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  -e K8DASH_ADDR=:9090 \
  fermdez96/k8dash:latest
```

**Docker hardened for production:**

```bash
docker run -d -p 8080:8080 \
  -e K8DASH_CORS_ORIGINS="https://dashboard.example.com" \
  -e K8DASH_TRUSTED_PROXIES="172.18.0.0/16" \
  -e K8DASH_CSRF=on \
  -e K8DASH_SESSION_TTL=8h \
  fermdez96/k8dash:latest
```

**Kubernetes** (edit the `env:` of the `Deployment` in `deploy/kubernetes.yaml`):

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
  # The initial setup token is best kept in a Secret:
  # - name: K8DASH_SETUP_TOKEN
  #   valueFrom:
  #     secretKeyRef:
  #       name: k8dash-bootstrap
  #       key: setupToken
```

**Binary:**

```bash
export KUBECONFIG=~/.kube/config
export K8DASH_ADDR=:8080
./k8dash
```

---

## Checking the applied configuration

On startup, K8Dash summarises the effective security policy in the log:

```
[k8dash] seguridad: CORS origins=https://dashboard.example.com
[k8dash] seguridad: proxies de confianza=1 redes
[k8dash] seguridad: protección anti-CSRF estricta (todas las mutaciones)
[k8dash] seguridad: duración de sesión=8h0m0s (con renovación automática)
```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```

> ℹ️ Server log messages are emitted in Spanish (`seguridad` = *security*, `proxies de
> confianza` = *trusted proxies*, `duración de sesión` = *session lifetime*). Keep the Spanish
> keyword when grepping the logs.
