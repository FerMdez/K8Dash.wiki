# 🔒 Authentication (optional login)

**🌐 Language:** [Español](Autenticacion) · English

K8Dash includes an **optional login** system that you can enable and configure the first time it
starts, or at any other moment, from **Settings → Security and access**. If you do not enable
it, the application works with no login.

> ⚠️ **Recommendation:** if you are going to expose the dashboard beyond your own machine (or to
> the Internet), **always** enable authentication and serve it behind [HTTPS](EN-Ingress-Exposure).

> 🚀 Production rollout? Follow the complete checklist in
> **[Production deployment](EN-Production-Deployment)**.

> ℹ️ The authentication configuration is **persisted on the server** (Kubernetes Secret
> `k8dash-auth`), so it is **global** for the whole dashboard and survives pod restarts. It
> requires RBAC `create`/`update` permission on `secrets` in the dashboard namespace (included
> in the [`deploy/kubernetes.yaml`](EN-Installation-Kubernetes) manifest).

---

## Available methods

In **Settings → Security and access**, the **Authentication method** selector offers three
options:

| Method | Description |
|--------|-------------|
| **Disabled** | No login. The application works as always (open access). |
| **Username and password** | Credentials managed by the dashboard itself. |
| **External provider (OIDC)** | Delegates access to your identity provider (IdP) via OIDC + OAuth2. |

---

## Method 1 - Username and password

Ideal for simple usage without depending on an external IdP.

### Options

| Field | Description |
|-------|-------------|
| **Username** | Local user name (e.g. `admin`). |
| **Password** | At least **6 characters**. When editing an existing configuration, leave it **blank to keep it unchanged**. |

The password is stored with a **PBKDF2-HMAC-SHA256** hash (210,000 iterations + random salt). It
is never stored in clear text.

### Steps

1. Go to **Settings → Security and access**.
2. In **Authentication method**, choose **Username and password**.
3. Fill in **Username** and **Password**.
4. Press **Save configuration**. From then on, every new browser will ask for credentials.

### Brute-force protection

It works at **two** complementary levels:

| Level | Threshold | Lockout |
|-------|-----------|---------|
| **Per IP** | 5 failed attempts from the same address | 5 min, doubling on each subsequent failure (up to 24 h) |
| **Global per account** | 15 failures against the same user from **any** origin | 5 min, doubling (up to 1 h) |

- The **global** level closes the vector of spreading the attack across many IP addresses.
- A successful login **resets both counters**.
- The login screen shows a countdown and disables the form during the lockout (HTTP `429`
  response with a `Retry-After` header).

> 🔀 So that the per-IP lockout correctly identifies the client when there is a proxy in front,
> declare its network in `K8DASH_TRUSTED_PROXIES` (see [Security](EN-Security)).

### Changing the password or the username

Sensitive changes require confirming the **current password**:

- changing the password,
- changing the user name,
- **disabling** authentication,
- migrating to **OIDC**.

The **Current password** field appears automatically in the form when the active method is
username and password. That way, even if somebody stole your session cookie, they could not
change your credentials or lock you out of the dashboard.

---

## Method 2 - External provider (OIDC + OAuth2)

Delegate authentication to your **identity provider**: Keycloak, Authentik, Google, Microsoft
Entra ID, Okta, Auth0, GitLab, etc. K8Dash uses **OpenID Connect** with automatic *discovery*
(it reads `<issuer>/.well-known/openid-configuration`), so all you need is the *issuer*, the
*client ID* and the *client secret*.

### How the flow works

1. The user clicks "Sign in with the provider" and K8Dash **redirects them to the IdP**.
2. The user authenticates at the IdP, which **returns** to K8Dash (to the *redirect URL*) with a
   code.
3. K8Dash **exchanges** the code for tokens (secure server-to-server channel) and **validates**
   the `id_token`:
   - it **verifies its cryptographic signature** against the **JWKS** published by the provider,
   - it checks `issuer`, `audience`, expiry and `nonce`,
   - it applies the **allow lists** (emails/groups) if you have defined any.
4. If everything checks out, the session is created.

> 🔐 **Requirement:** the **Issuer URL must use `https://`**. Only `http://` towards `localhost`
> is accepted (development). If your internal IdP has no TLS and you accept the risk, you can
> start with `K8DASH_OIDC_ALLOW_INSECURE_ISSUER=1` (see [Security](EN-Security)).

### OIDC form options

| Field | Required | Description |
|-------|:--------:|-------------|
| **Issuer URL** | ✅ | Base URL of the provider (for *discovery*). E.g. `https://accounts.google.com` or `https://idp.example.com/realms/my-realm`. |
| **Client ID** | ✅ | Identifier of the application/client registered in the IdP. |
| **Client Secret** | ➖ | Client secret provided by the IdP. When editing, leave it **blank to keep** the stored one. |
| **Redirect URL** | ➖ | Callback URL registered in the IdP. If left empty, it is inferred automatically as `https://YOUR-DOMAIN/api/auth/oidc/callback`. |
| **Scopes** | ➖ | Space-separated. Default: `openid profile email`. Add `groups` if you are going to filter by groups. `openid` is always included. |
| **Allowed emails** | ➖ | Comma-separated list. If left empty, **any** user authenticated by the IdP can get in. |
| **Allowed groups** | ➖ | Comma-separated list. Requires the IdP to include the groups claim in the `id_token`. |
| **Groups claim** | ➖ | Name of the `id_token` claim holding the groups. Default: `groups`. |

> 🔑 **The Redirect URL / callback is always:** `https://YOUR-DOMAIN/api/auth/oidc/callback`
> You must register it **exactly** in your IdP. Use `https://` (not `http://`) in production.

### General steps

1. In your IdP, create an **OAuth2-OIDC application / client** of type *Web / Confidential*
   (with a client secret).
2. Register the **Redirect URI**: `https://YOUR-DOMAIN/api/auth/oidc/callback`.
3. Copy the **Issuer URL**, the **Client ID** and the **Client Secret**.
4. In K8Dash: **Settings → Security and access → External provider (OIDC)** and fill in the
   fields.
5. *(Optional)* Restrict access with **Allowed emails** or **Allowed groups** (for groups, add
   the `groups` scope and, if your IdP uses a different claim name, adjust it in **Groups
   claim**).
6. **Save configuration** and test the sign-in.

---

## 🧩 Examples per identity provider

In every case, the **Redirect URI** to register is:
`https://YOUR-DOMAIN/api/auth/oidc/callback`.

### 🟣 Keycloak

1. In your *realm*, go to **Clients → Create client**.
   - *Client type:* **OpenID Connect**. *Client ID:* `k8dash`.
   - Enable **Client authentication** (confidential client) and **Standard flow**.
   - **Valid redirect URIs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. On the **Credentials** tab, copy the **Client Secret**.
3. *(Groups, optional)* In **Client scopes** add/create a **Group Membership** *mapper* with
   *Token Claim Name* = `groups` (tick *Add to ID token*).

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://keycloak.example.com/realms/MY-REALM` |
| Client ID | `k8dash` |
| Client Secret | *(the one copied from Credentials)* |
| Scopes | `openid profile email groups` |
| Groups claim | `groups` |

### 🟠 Authentik

1. **Applications → Providers → Create → OAuth2/OpenID Provider.**
   - *Client type:* **Confidential**.
   - **Redirect URIs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
   - Signing key: the one you use by default.
2. Create the **Application** and link it to the provider.
3. Copy the provider's **Client ID** and **Client Secret**.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://authentik.example.com/application/o/k8dash/` |
| Client ID | *(from the provider)* |
| Client Secret | *(from the provider)* |
| Scopes | `openid profile email` (add `groups` if you define a groups scope) |

> Authentik's exact *issuer* is shown in the provider as **OpenID Configuration Issuer**.

### 🔵 Google (Google Cloud / Workspace)

1. In the [Google Cloud Console](https://console.cloud.google.com/) → **APIs & Services →
   Credentials → Create credentials → OAuth client ID**.
   - *Application type:* **Web application**.
   - **Authorised redirect URIs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. Copy the **Client ID** and the **Client secret**.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://accounts.google.com` |
| Client ID | `xxxxxxxx.apps.googleusercontent.com` |
| Client Secret | *(the client secret)* |
| Scopes | `openid profile email` |
| Allowed emails | *(recommended)* your emails: `ana@yourcompany.com, bob@yourcompany.com` |

> Google does not expose groups in the `id_token` by default; use **Allowed emails** to restrict
> access.

### 🟦 Microsoft Entra ID (Azure AD)

1. **Azure Portal → Microsoft Entra ID → App registrations → New registration.**
   - **Redirect URI** (type *Web*): `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. In **Certificates & secrets** create a **client secret** and copy its value.
3. Note down the **Application (client) ID** and the **Directory (tenant) ID**.
4. *(Groups, optional)* In **Token configuration → Add groups claim**, add the groups to the ID
   token.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://login.microsoftonline.com/TENANT_ID/v2.0` |
| Client ID | *(Application/client ID)* |
| Client Secret | *(the secret you created)* |
| Scopes | `openid profile email` |
| Groups claim | `groups` (if you enabled the groups claim) |

### 🟢 Okta

1. **Admin → Applications → Create App Integration → OIDC - OpenID Connect → Web Application.**
   - **Sign-in redirect URIs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. Copy the **Client ID** and **Client secret**.
3. *(Groups, optional)* Add a `groups` *claim* in the *Authorization Server*.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://YOUR-DOMAIN.okta.com` (or `https://YOUR-DOMAIN.okta.com/oauth2/default`) |
| Client ID | *(from the app)* |
| Client Secret | *(from the app)* |
| Scopes | `openid profile email` (add `groups` if you configure it) |
| Groups claim | `groups` |

### 🟧 Auth0

1. **Dashboard → Applications → Create Application → Regular Web Application.**
   - In **Settings → Allowed Callback URLs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. Copy the **Client ID** and **Client Secret**.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://YOUR-TENANT.eu.auth0.com/` (include the trailing slash) |
| Client ID | *(from the app)* |
| Client Secret | *(from the app)* |
| Scopes | `openid profile email` |

### 🦊 GitLab (as an OIDC IdP)

1. **Preferences/Group → Applications → Add new application.**
   - **Redirect URI:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
   - **Scopes:** tick `openid`, `profile`, `email`.
2. Copy the **Application ID** (Client ID) and the **Secret**.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://gitlab.com` (or your self-hosted GitLab URL) |
| Client ID | *(Application ID)* |
| Client Secret | *(Secret)* |
| Scopes | `openid profile email` |

---

## Restricting access by email or group

By default, **any** user your IdP authenticates can get in. To limit it:

- **Allowed emails:** a list of specific email addresses, comma-separated. Only those users get
  in. It is the simplest option and works with every provider.
- **Allowed groups:** a list of groups, comma-separated. It requires the `id_token` to include
  the groups claim (add the `groups` scope and configure the *mapper* in your IdP). If your IdP
  uses a different claim name (e.g. `roles`), state it in **Groups claim**.

> If you define both lists, access is granted when the user matches **either** of them (allowed
> email **or** membership of an allowed group).

---

## Session lifetime

- Sessions expire after **12 h** and are **renewed automatically** while you use the dashboard:
  in practice, they only close after 12 h of **inactivity**.
- You can tune it with `K8DASH_SESSION_TTL` (e.g. `8h`, `30m`). The value `0` keeps the
  behaviour of earlier versions: sessions that **never expire**.
- The cookie is signed with HMAC-SHA256, is `HttpOnly` and `SameSite=Lax`, and is marked
  `Secure` over HTTPS.
- Every new browser will ask for credentials the first time.

### Closing all sessions

In **Settings → Security and access** there is a **Close all sessions** button: it invalidates
at once every open session in any browser, device and dashboard replica. **Your current session
is preserved.**

Use it if you suspect a cookie has been stolen or if somebody left the session open on a shared
computer.

> The cookie is marked as `Secure` when the request arrives over HTTPS (directly or through a
> **trusted proxy** that sets `X-Forwarded-Proto: https`; see `K8DASH_TRUSTED_PROXIES` in
> [Security](EN-Security)). **Serve the dashboard behind TLS in production.**

---

## Protecting the initial setup

While authentication is **not configured yet**, anyone with network access could enable it with
their own credentials. To seal that window, start K8Dash with:

```bash
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

The **Security and access** form will then ask for that token before allowing authentication to
be configured for the first time. You can remove the variable once the login is active.

> If you do not set this variable, the initial setup works just like in earlier versions.

---

## Disabling the login

- From the settings: **Settings → Security and access → Disabled → Save**.
- If you get locked out (forgotten password, IdP down), use the emergency variable
  `K8DASH_AUTH_DISABLED=1` at startup to regain access **without login** and reconfigure it
  (see [Configuration](EN-Configuration)).

---

## OIDC troubleshooting

> ℹ️ The error messages below are shown by the server in Spanish; the English meaning is given
> in brackets.

| Symptom | Usual cause / fix |
|---------|-------------------|
| *"el emisor del token no coincide"* [the token issuer does not match] | The **Issuer URL** does not match the token's `iss`. Copy it verbatim from the IdP *discovery* document (keep or drop the trailing slash as it states). |
| *"la audiencia del token no coincide"* [the token audience does not match] | K8Dash's **Client ID** does not match the one registered in the IdP. |
| *"La Issuer URL debe usar https://"* [the Issuer URL must use https://] | TLS is required on the *issuer* for security. Use `https://`, or `K8DASH_OIDC_ALLOW_INSECURE_ISSUER=1` if it is an internal IdP without TLS and you accept the risk. |
| *"no se pudo verificar la firma del token del proveedor"* [could not verify the provider token signature] | The IdP does not publish a reachable `jwks_uri`, or uses an unsupported algorithm. Check that *discovery* includes `jwks_uri` and that K8Dash can reach that URL. As a last resort: `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY=1`. |
| *"el issuer publicado por el proveedor no coincide"* [the issuer published by the provider does not match] | The `issuer` field of the *discovery* document differs from the configured one. Copy exactly the one the IdP publishes. |
| *"el nonce del token no coincide"* [the token nonce does not match] | The IdP does not return the `nonce` claim. Make sure it propagates it in the `id_token`. |
| *"el flujo de acceso ha caducado"* [the sign-in flow has expired] | More than 10 min elapsed between starting the login and returning from the IdP. Try again. |
| Redirection fails / *redirect_uri mismatch* | The **Redirect URI** registered in the IdP is not exactly `https://YOUR-DOMAIN/api/auth/oidc/callback`. |
| The **groups** filter is not applied | The `groups` scope is missing or the claim has another name: adjust it in **Groups claim**. |
| *"no se pudo contactar con el proveedor"* [could not contact the provider] | The K8Dash server cannot reach the *issuer* (network/DNS/firewall) or *discovery* does not respond. |

More help in [Troubleshooting](EN-Troubleshooting).

---

## Next steps

- Harden the server (CORS, headers, CSRF, sessions): [🛡️ Security](EN-Security).
- Serve the dashboard with HTTPS and your own domain: [Exposure with Ingress and TLS](EN-Ingress-Exposure).
- Complete checklist: [🚀 Production deployment](EN-Production-Deployment).
- Other interface preferences: [Dashboard settings](EN-Dashboard-Settings).
