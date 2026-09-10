# 🛡️ Security (CORS, headers, CSRF and sessions)

**🌐 Language:** [Español](Seguridad) · English

This page gathers all the **hardening** options of the K8Dash server. They are all configured
with **environment variables** at startup, like the rest of the settings (see
[Configuration](EN-Configuration)).

> ✅ **Compatibility:** the default values reproduce the behaviour of earlier versions wherever
> doing so poses no direct risk. An existing installation **keeps working the same after
> upgrading**, with nothing to change.

> ⚠️ Remember that K8Dash inherits the permissions of the ServiceAccount it runs with. These
> options protect **access to the dashboard**; the scope of what whoever gets in can do is
> defined by **RBAC** (see [Deploy on Kubernetes](EN-Installation-Kubernetes)).

---

## Quick summary

| I want to... | Variable |
|--------------|----------|
| Limit which websites can call the API | `K8DASH_CORS_ORIGINS` |
| Allow the dashboard to be shown in an iframe | `K8DASH_FRAME_OPTIONS` |
| Tune or disable the CSP | `K8DASH_CSP` |
| Declare which is my proxy/Ingress | `K8DASH_TRUSTED_PROXIES` |
| Harden or relax the anti-CSRF protection | `K8DASH_CSRF` |
| Change how long a session lasts | `K8DASH_SESSION_TTL` |
| Protect the initial login setup | `K8DASH_SETUP_TOKEN` |

**Recommended production configuration:**

```bash
K8DASH_CORS_ORIGINS="https://dashboard.example.com"
K8DASH_TRUSTED_PROXIES="10.42.0.0/16"    # your Ingress network
K8DASH_CSRF=on
K8DASH_SESSION_TTL=8h
K8DASH_SETUP_TOKEN="<long random token>"
```

> 🚀 Rolling K8Dash out to production? Follow the complete
> **[Production deployment](EN-Production-Deployment)** guide: it gathers these variables into
> a single checklist together with the rest of the recommendations (HTTPS, RBAC,
> `NetworkPolicy`, versioning…).

---

## 🌐 CORS

**CORS** (*Cross-Origin Resource Sharing*) controls which web pages hosted on **other domains**
can read the responses of the K8Dash API from a user's browser.

By default **any origin** is allowed (`*`), which is convenient in development but lax in
production: if someone in your organisation visits a malicious website while having an open
session, that website could read cluster data.

### Variables

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_CORS_ORIGINS` | `*` | Allowed origins (`Access-Control-Allow-Origin`). `*` or a comma-separated list. |
| `K8DASH_CORS_METHODS` | `GET, POST, PUT, DELETE, OPTIONS` | Allowed methods (`Access-Control-Allow-Methods`). |
| `K8DASH_CORS_HEADERS` | `Content-Type, Authorization` | Allowed headers (`Access-Control-Allow-Headers`). |
| `K8DASH_CORS_CREDENTIALS` | `false` | Adds `Access-Control-Allow-Credentials: true`. Requires an explicit list of origins. |
| `K8DASH_CORS_MAX_AGE` | *(unset)* | Seconds the *preflight* is cached (`Access-Control-Max-Age`). |

### Examples

```bash
# A single domain (the usual case)
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"

# Several domains
export K8DASH_CORS_ORIGINS="https://dashboard.example.com, https://admin.example.com"

# Custom methods and headers
export K8DASH_CORS_METHODS="GET, POST, OPTIONS"
export K8DASH_CORS_HEADERS="Content-Type, Authorization, X-CSRF-Token"
```

### How it behaves

- With `*`: it replies `Access-Control-Allow-Origin: *` (classic behaviour).
- With a **list**: the exact origin is returned and `Vary: Origin` is added so intermediate
  caches are not poisoned. Origins **not listed receive no CORS header at all**, so the browser
  blocks reading the response.

> 💡 **The dashboard is not affected.** The SPA is served from the same origin as the API, so
> restricting CORS only limits **third parties**. If the dashboard stops working after changing
> it, check that you are browsing through the domain you declared.

---

## 🛡️ Security headers

K8Dash adds standard headers to all its responses to reduce the attack surface in the browser.

| Header | Variable | Default | Protects against |
|--------|----------|---------|------------------|
| `Content-Security-Policy` | `K8DASH_CSP` | strict `self` policy | XSS and loading external resources |
| `X-Frame-Options` | `K8DASH_FRAME_OPTIONS` | `DENY` | *clickjacking* |
| `X-Content-Type-Options` | *(fixed)* | `nosniff` | *MIME sniffing* |
| `Referrer-Policy` | `K8DASH_REFERRER_POLICY` | `same-origin` | leaking internal URLs |
| `Permissions-Policy` | `K8DASH_PERMISSIONS_POLICY` | camera/mic/geo off | improper access to browser APIs |
| `Strict-Transport-Security` | `K8DASH_HSTS` | `max-age=31536000; includeSubDomains` | *downgrade* to HTTP |

### Important notes

- **HSTS is only sent over HTTPS.** A local deployment without TLS never receives it, so it
  cannot accidentally lock you out.
- The **port-forward proxy** (`/api/portforward/{id}/proxy/...`) is **excluded** from these
  headers: it serves third-party applications that our CSP would break.
- Any header can be disabled with the value `off`.

### Examples

```bash
# Allow embedding the dashboard in your internal portal
export K8DASH_FRAME_OPTIONS="SAMEORIGIN"
export K8DASH_CSP="default-src 'self'; frame-ancestors 'self'"

# Disable the CSP entirely (not recommended)
export K8DASH_CSP=off

# More aggressive HSTS, with preload
export K8DASH_HSTS="max-age=63072000; includeSubDomains; preload"
```

---

## 🔀 Trusted proxies

The `X-Forwarded-For`, `X-Forwarded-Proto` and `X-Forwarded-Host` headers can be **written by
any client**: they are only trustworthy when added by a proxy of yours.

K8Dash uses them for three things:

1. Identifying the client IP in the login **brute-force control**.
2. Deciding whether the connection is HTTPS and marking the **session cookie** as `Secure`.
3. Inferring the OIDC **Redirect URL** when it is not configured.

That is why they are only accepted when the request arrives from a network declared as trusted.

| Value | Meaning |
|-------|---------|
| *(unset)* | **Default:** loopback + private networks (RFC1918, link-local, IPv6 ULA, CGNAT). Covers the normal Kubernetes/Docker case. |
| `10.0.0.0/8, 192.168.1.10` | A list of CIDRs and/or specific IPs. |
| `none` | Trust no header (always use the socket IP). |
| `all` | Trust anyone (**behaviour of earlier versions**). |

```bash
# Only your Ingress (the safest if you know its network)
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"

# K8Dash exposed directly, with no proxy in front
export K8DASH_TRUSTED_PROXIES="none"
```

### How the real IP is resolved

When there are several hops, the `X-Forwarded-For` chain is walked **from right to left**,
discarding the addresses that are known proxies. The first **untrusted** node is the real
client, so the entries an attacker may have injected at the start of the list are ignored.

> ⚠️ If you set `none` but you **do** have a proxy in front, every login attempt will appear to
> come from the proxy IP and the brute-force lockout will affect all users at once. Declare your
> network correctly.

---

## 🔑 Anti-CSRF protection

A **CSRF** attack makes your browser perform actions in the dashboard without you noticing,
taking advantage of the fact that you are already signed in (for example, deleting a Deployment
when you visit a malicious website).

K8Dash protects every operation that **modifies** state (`POST`, `PUT`, `PATCH`, `DELETE`) with
a token:

1. The server issues the `k8dash_csrf` cookie with a signed token (readable by JavaScript).
2. The frontend echoes that value in the `X-CSRF-Token` header on every mutation.
3. The server checks that header and cookie match and that the signature is valid.

A third-party website can make the browser **send** the cookie, but it **cannot read it**
(same-origin policy), so it cannot build the header.

### Modes

| `K8DASH_CSRF` value | Behaviour |
|---------------------|-----------|
| `auto` *(default)* | Required only for **browser** requests (those including `Origin`, `Referer` or `Sec-Fetch-Site`). **Scripts, `curl` and CI integrations keep working unchanged.** |
| `on` | **Always** required, including programmatic clients. |
| `off` | Disabled (previous behaviour). |

```bash
export K8DASH_CSRF=on
```

### Using the API in `on` mode

Get the token from the `k8dash_csrf` cookie (or from the `csrf` field of
`GET /api/auth/config`) and send it in the header:

```bash
# 1. Log in, saving the cookies
curl -c cookies.txt -X POST https://dashboard.example.com/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"your-password"}'

# 2. Extract the token from the cookie
TOKEN=$(grep k8dash_csrf cookies.txt | awk '{print $7}')

# 3. Use it on mutations
curl -b cookies.txt -X DELETE \
  -H "X-CSRF-Token: $TOKEN" \
  https://dashboard.example.com/api/pods/default/my-pod
```

> The port-forward proxy is exempt from this check: the forwarded applications do not know our
> token.

---

## ⏱️ Session lifetime and revocation

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_SESSION_TTL` | `12h` | Session lifetime. Accepts Go format (`8h`, `30m`) or seconds (`3600`). `0` = **no expiry** (previous behaviour). |

### Automatic renewal

The session **renews itself** while you use the dashboard: once it has consumed more than half
of its lifetime, the next request reissues the cookie with a new date. In practice this means it
**only closes after 12h of inactivity**, not every 12h of use.

```bash
# Shorter sessions
export K8DASH_SESSION_TTL=2h

# Keep the previous behaviour (sessions that never expire)
export K8DASH_SESSION_TTL=0
```

### Closing all sessions

In **Settings → Security and access** you will find the **Close all sessions** button. It
invalidates at once every open session in any browser, device and dashboard replica. **Your
current session is preserved.**

Use it if you suspect a cookie has been stolen or if somebody left the session open on a shared
computer.

> Technically it increments a "generation" counter persisted alongside the configuration, so
> every cookie issued before stops validating. It is also available in the API:
> `POST /api/auth/sessions/revoke`.

---

## 🔐 Protecting the access configuration

### A session is always required

With authentication **enabled**, modifying the access configuration (`PUT /api/auth/config`)
**always** requires a valid session.

### Current password for sensitive changes

In addition, with the **username and password** method the **current password** is required to:

- change the password,
- change the user name,
- **disable** authentication,
- migrate to **OIDC**.

That way, even if somebody steals your session cookie, they cannot change your credentials or
lock you out of your own dashboard. The field appears automatically in
**Settings → Security and access**.

### 🔑 Two-step verification (2FA)

With the **username and password** method you can enable an optional **second factor (2FA)**: in
addition to your password, sign-in asks for a temporary code from an authenticator app
(**Google Authenticator**, **Microsoft Authenticator**, Authy, etc.). That way, a leaked password
is **not enough** to get in. Enabling it generates **backup codes** (single-use, shown only once)
to recover access if you lose your phone, and you can **remember the device** so that browser does
not ask for the code again for 30 days. It is the recommended protection for accounts with
administrative access.

> Detailed steps in [Authentication → Two-step verification (2FA)](EN-Authentication#-two-step-verification-2fa).

### Initial setup token

When authentication is **not configured yet**, anyone with network access could enable it with
their own credentials and take over the dashboard. To seal that initial window, set:

```bash
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

With this variable set, the **Security and access** form will ask for the token before allowing
authentication to be configured for the first time. You can remove it once the login is active.

> 💡 If you do not set this variable, the initial setup works exactly as in earlier versions.

---

## 🪪 OIDC flow security

Besides validating `issuer`, `audience`, `nonce` and expiry, K8Dash now:

- **Cryptographically verifies the `id_token` signature** against the **JWKS** published by your
  provider (`jwks_uri` from *discovery*). It supports RS256/384/512, PS256/384/512 and
  ES256/384/512, and rejects tokens with `alg: none`. The JWKS is cached and only refreshed when
  the IdP rotates its keys.
- **Checks that the `issuer` published** in the *discovery* document matches the configured one.
- **Requires `https://`** in the Issuer URL. `http://` is allowed only towards `localhost`
  (development).

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | `false` | Allows a remote `http://` *issuer*. Only for internal IdPs on isolated networks. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | `false` | Disables signature verification. An escape hatch for providers with no usable JWKS. |

> ⚠️ Both variables **reduce security**. Use them only if your provider forces you to and you
> understand the implications.

### Background session renewal

So that users are not confronted with the provider screen every time the session expires,
K8Dash stores the IdP's `refresh_token` and exchanges it behind the scenes when needed.

| Aspect | How it is protected |
|--------|---------------------|
| **Storage** | `k8dash_oidc_rt` cookie **encrypted and authenticated with AES-256-GCM**. The key is derived from the session secret persisted in the `k8dash-auth` Secret, with domain separation from the cookie-signing key. |
| **Browser access** | The cookie is **`HttpOnly`**: no JavaScript (not even an XSS) can read it. It is also `SameSite=Lax` and `Secure` over HTTPS. |
| **Tampering** | AES-GCM authenticates the contents: altering a single byte invalidates the cookie. |
| **Cross-reuse** | The token is **bound to the issuer and Client ID** it was obtained with: change provider or client and it is discarded rather than sent to a different IdP. |
| **Re-validation** | **Every renewal** re-verifies the `id_token` signature, `issuer`, audience, expiry and the email/group **allow lists**. A disabled account, or one removed from an allowed group, loses access promptly. |
| **Revocation** | *Close all sessions* invalidates the `refresh_token`s (they are anchored to the session *epoch*) **and flags the affected browsers so they must sign in explicitly**, preventing silent SSO from letting them back in. Signing out does the same for the current browser. |
| **Maximum lifetime** | `K8DASH_OIDC_REFRESH_TTL` (7 days by default) caps how long it is accepted, regardless of what the IdP says. |
| **IdP abuse** | Concurrent renewals are **serialised** and failures are remembered with backoff, avoiding request storms against the provider. |

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_OIDC_REFRESH` | `true` | Background renewal using the `refresh_token`. `0` disables it (back to the previous behaviour). |
| `K8DASH_OIDC_REFRESH_TTL` | `168h` | Local maximum lifetime of the `refresh_token`. `0` = no local limit (the IdP decides). |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Silent SSO retry (`prompt=none`) before showing the sign-in screen. |

> 🔒 **Recommended hardening:** combine a **short** `K8DASH_SESSION_TTL` (4-8 h) with a longer
> `K8DASH_OIDC_REFRESH_TTL`. That way the session cookie (the one travelling on every request)
> has a narrow window of usefulness, while convenience comes from the `refresh_token`, which
> **re-validates the identity against the IdP** on every use.
>
> In highly sensitive environments you can disable both mechanisms
> (`K8DASH_OIDC_REFRESH=0` and `K8DASH_OIDC_SILENT_LOGIN=0`) to force an explicit
> authentication at the IdP every time the session expires.

See also: [Authentication](EN-Authentication).

---

## 🚫 Brute-force protection

The login is protected at **two levels**:

| Level | Threshold | Lockout |
|-------|-----------|---------|
| **Per IP** | 5 failed attempts | 5 min, doubling on each subsequent failure (up to 24h) |
| **Global per account** | 15 failures against the same user from **any** origin | 5 min, doubling (up to 1 h) |

The second level closes the vector of spreading the attack across many IP addresses. A
successful login **resets both counters**.

The login screen shows a countdown and disables the form while the lockout lasts (HTTP `429`
response with a `Retry-After` header).

> If you lock yourself out, you can regain access by starting with `K8DASH_AUTH_DISABLED=1`
> (see [Configuration](EN-Configuration)).

---

## ✅ Production checklist

> 🚀 This list covers the **server security** items. The extended version, which also includes
> exposure, RBAC, versioning and post-deployment verification, lives in
> **[Production deployment](EN-Production-Deployment)**.

- [ ] **Authentication enabled** ([Authentication](EN-Authentication)).
- [ ] Dashboard served **behind HTTPS** ([Exposure with Ingress and TLS](EN-Ingress-Exposure)).
- [ ] `K8DASH_CORS_ORIGINS` restricted to your domain.
- [ ] `K8DASH_TRUSTED_PROXIES` pointing at your Ingress network.
- [ ] `K8DASH_CSRF=on`.
- [ ] `K8DASH_SESSION_TTL` in line with your internal policy.
- [ ] `K8DASH_SETUP_TOKEN` set during the initial deployment.
- [ ] ServiceAccount **RBAC** limited to what is needed.
- [ ] A `NetworkPolicy` restricting who can reach the pod.
- [ ] A **long** password (much longer than the 6-character minimum) or, better, OIDC with
      email/group allow lists.

---

## Checking the applied configuration

On startup, K8Dash summarises its security policy in the log:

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

You can also verify the headers from the outside:

```bash
curl -I https://dashboard.example.com/
```

---

## Next steps

- Complete production checklist: [🚀 Production deployment](EN-Production-Deployment).
- Configure the login: [Authentication](EN-Authentication).
- The rest of the startup variables: [Configuration](EN-Configuration).
- Publish the dashboard with TLS: [Exposure with Ingress and TLS](EN-Ingress-Exposure).
