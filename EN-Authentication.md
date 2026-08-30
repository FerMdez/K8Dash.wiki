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
| **Per IP** | 5 failed attempts from the same address | 5 min, doubling on each subsequent failure (up to 24h) |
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

1. The user clicks "Continue with your identity provider" and K8Dash **redirects them to the
   IdP**.
2. The user authenticates at the IdP, which **returns** to K8Dash (to the *redirect URL*) with a
   code.
3. K8Dash **exchanges** the code for tokens (secure server-to-server channel) and **validates**
   the `id_token`:
   - it **verifies its cryptographic signature** against the **JWKS** published by the provider,
   - it checks `issuer`, `audience`, expiry and `nonce`,
   - it applies the **allow lists** (emails/groups) if you have defined any.
4. If everything checks out, the session is created and the **`refresh_token`** is stored so it
   can be renewed later without showing the provider screen again
   (see [Long-lived OIDC sessions](#-long-lived-oidc-sessions-refresh_token)).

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
| **Scopes** | ➖ | Space-separated. Default: `openid profile email`. Add `groups` if you are going to filter by groups. `openid` is always included, and `offline_access` is added **only** if your IdP advertises it in its *discovery* document. |
| **Allowed emails** | ➖ | Comma-separated list. If left empty, **any** user authenticated by the IdP can get in. |
| **Allowed groups** | ➖ | Comma-separated list. Requires the IdP to include the groups claim in the `id_token`. |
| **Groups claim** | ➖ | Name of the `id_token` claim holding the groups. Default: `groups`. |

> 🔑 **The Redirect URL / callback is always:** `https://YOUR-DOMAIN/api/auth/oidc/callback`
> You must register it **exactly** in your IdP. Use `https://` (not `http://`) in production.

### General steps

1. In your IdP, create an **OAuth2-OIDC application / client** of type *Web / Confidential*
   (with a client secret).
2. Enable the required ***grant types*** (see the next section):
   - **Authorization Code** (mandatory),
   - **Refresh Token** (**strongly recommended**: without it the session cannot renew itself).
3. Register the **Redirect URI**: `https://YOUR-DOMAIN/api/auth/oidc/callback`.
4. Copy the **Issuer URL**, the **Client ID** and the **Client Secret**.
5. In K8Dash: **Settings → Security and access → External provider (OIDC)** and fill in the
   fields.
6. *(Optional)* Restrict access with **Allowed emails** or **Allowed groups** (for groups, add
   the `groups` scope and, if your IdP uses a different claim name, adjust it in **Groups
   claim**).
7. **Save configuration** and test the sign-in.

---

## 🔑 Grant types to enable in the IdP

This is by far the most common source of confusion. In short:

| Grant type | Required? | What K8Dash uses it for |
|------------|:---------:|-------------------------|
| **Authorization Code** (`authorization_code`) | ✅ **Mandatory** | The sign-in flow itself: the IdP returns a `code` that K8Dash exchanges for tokens from the server. |
| **Refresh Token** (`refresh_token`) | ✅ **Strongly recommended** | Renews the session **in the background**. **Without this grant, once the session expires (12h by default) the "Continue with your identity provider" screen shows up again.** |
| **Implicit** | ❌ No | Deprecated and insecure. Leave it **disabled**. |
| **Password / Resource Owner** | ❌ No | K8Dash never sees the user's password. Leave it **disabled**. |
| **Client Credentials** | ❌ No | Machine-to-machine only; not applicable to a user login. |
| **Device Code / JWT Bearer / SAML2 Bearer** | ❌ No | Not used. |

> ✅ **Short answer:** with only **"Code"** enabled, sign-in works but the session **cannot
> renew itself**. Also enable **"Refresh Token"** so the dashboard keeps the session alive
> without going through the provider screen again.

### The `offline_access` scope

Some providers (**Microsoft Entra ID**, **Auth0**, **Okta**, **WSO2 Identity Server**,) also
require the **`offline_access`** scope in order to hand out a `refresh_token`.

K8Dash handles this **automatically**: it reads the provider's discovery document
(`/.well-known/openid-configuration`) and adds `offline_access` to the request **only if the
IdP advertises it** under `scopes_supported`. Nothing to configure, and no `invalid_scope`
errors with providers that do not support it.

> If your IdP requires scopes to be **explicitly allowed per client** (Okta, Auth0), make sure
> **`offline_access` is authorised** in the application settings.

---

## 🔄 Long-lived OIDC sessions (`refresh_token`)

### The problem

The K8Dash session cookie lasts **12h** and renews itself **while you are using** the
dashboard. But if you close the browser and come back the next day, that cookie is already
gone: previously this meant seeing the *"Continue with your identity provider"* screen again,
even though your IdP session was still perfectly alive.

### How K8Dash solves it

**Three mechanisms** are applied in cascade, from the most transparent to the most visible:

| # | Mechanism | What happens |
|:-:|-----------|--------------|
| 1 | **Valid session cookie** | Immediate access. It is also renewed once half of its lifetime has elapsed. |
| 2 | **`refresh_token` renewal** | The server exchanges the stored `refresh_token` for fresh tokens at the IdP, re-validates the `id_token` and issues a new session. **The user sees absolutely nothing.** |
| 3 | **Silent SSO (`prompt=none`)** | If no usable `refresh_token` is available, the user is redirected to the IdP with `prompt=none`. If they still have a session there, they come back authenticated without clicking anything; otherwise the IdP replies `login_required` and **only then** the sign-in screen appears. |

**Result:** with "Refresh Token" enabled in the IdP, users stop hitting the provider screen in
their day-to-day use.

### Where the `refresh_token` is stored

- In a dedicated cookie (`k8dash_oidc_rt`) **encrypted with AES-256-GCM** using a key derived
  from the session secret that K8Dash persists in the `k8dash-auth` Secret.
- The cookie is **`HttpOnly`** (no JavaScript can read it), `SameSite=Lax` and `Secure` over
  HTTPS. The browser holds it but **cannot read or tamper with** its contents.
- Because it travels encrypted in the cookie, **any replica** of the dashboard can use it (they
  all share the secret) with no shared session store required.

### `refresh_token` rotation

Many IdPs (Auth0, Keycloak, WSO2 with rotation enabled) **issue a brand-new `refresh_token` and
invalidate the previous one** on every use. K8Dash accounts for this:

- It **serialises** concurrent renewals, so a burst of browser requests results in **a single**
  exchange with the IdP instead of dozens stepping on each other.
- It always stores the most recent token and **slides the expiry window**.
- It **proactively refreshes** the `refresh_token` of active users, so a short-lived token
  never expires as long as you sign in regularly.

### What stops the renewal

The session stops renewing itself (and sign-in is requested again) when:

- the user clicks **Sign out**;
- **Close all sessions** is used (except in the very browser that triggered it);
- the IdP **revokes or expires** the `refresh_token` (replies `invalid_grant`);
- the user **no longer matches** the email/group allow lists (the `id_token` is re-validated on
  every renewal);
- the **provider or Client ID is changed**, or OIDC mode is turned off;
- `K8DASH_OIDC_REFRESH_TTL` (**7 days** by default) elapses without using the dashboard.

### 🚪 Forced re-authentication: signing out and revoking for real

Two actions must **cut access effectively**, and clearing cookies is not enough: if the user
still has a session open at the IdP, silent SSO would let them straight back in and the action
would appear to have done nothing.

That is why K8Dash **flags the browser** as *pending explicit authentication* when:

| Action | Effect |
|--------|--------|
| **Sign out** | That browser is flagged. |
| **Close all sessions** | **Every** browser is flagged (except the one running the action). |

While the flag is active:

- the session is **not** renewed with the `refresh_token` (which is deleted as well),
- silent SSO (`prompt=none`) is **not** allowed,
- clicking *"Continue with your identity provider"* sends **`prompt=login`** (plus `max_age=0`)
  so the IdP **asks for credentials again**, even if the user is still authenticated there.

The flag is only cleared once the user completes an **interactive login**: the
username/password form, or the return from the IdP after a normal (non-silent) sign-in flow.

> 🔒 The flag travels in the `k8dash_reauth` cookie, **HMAC-signed** and `HttpOnly`. Its effect
> is **restrictive** (it forces authentication, it never grants access), so deleting it gains an
> attacker nothing: the session cookie and the `refresh_token` remain invalidated by the
> revocation *epoch*.

> ⚠️ **Close all sessions does not end the user's session at the IdP** (K8Dash cannot do that:
> it is a separate system). What it guarantees is that **nobody gets into the dashboard without
> authenticating again**. If you also want to terminate the provider session, do it from its own
> admin console.

### Related environment variables

| Variable | Default | Description |
|----------|---------|-------------|
| `K8DASH_OIDC_REFRESH` | `true` | Background session renewal using the `refresh_token`. Set to `0` to disable it. |
| `K8DASH_OIDC_REFRESH_TTL` | `7d` (`168h`) | How long K8Dash keeps the `refresh_token`. This is how long you may stay **away** before having to go through the IdP again. `0` = no local limit (the IdP decides). |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Silent SSO retry (`prompt=none`) before showing the sign-in screen. `0` disables it. |
| `K8DASH_SESSION_TTL` | `12h` | Lifetime of the dashboard session cookie. |

```bash
# Example: short (safer) dashboard session but a week-long renewal window,
# so users never see the IdP screen during day-to-day use.
export K8DASH_SESSION_TTL=4h
export K8DASH_OIDC_REFRESH_TTL=168h
```

> ⚖️ **Recommended balance:** a **short** `K8DASH_SESSION_TTL` (4-12h) limits the window in
> which a stolen cookie is useful, while the `refresh_token` preserves convenience. Identity is
> **re-validated against the IdP on every renewal**, so a disabled account loses access quickly.

---

## 🧩 Examples per identity provider

In every case, the **Redirect URI** to register is:
`https://YOUR-DOMAIN/api/auth/oidc/callback`.

### Quick reference: grant types per provider

| Provider | Grant types to enable | Needs `offline_access`? |
|----------|-----------------------|:-----------------------:|
| **WSO2 Identity Server** | `Code` + **`Refresh Token`** | ✅ Yes *(K8Dash adds it automatically)* |
| **Keycloak** | *Standard flow* (refresh is included) | ❌ No |
| **Authentik** | `authorization-code` + **`refresh-token`** | ❌ No |
| **Google** | *(implicit in "Web application")* | ❌ No *(uses `access_type=offline`, automatic)* |
| **Microsoft Entra ID** | *(implicit)* | ✅ Yes *(K8Dash adds it automatically)* |
| **Okta** | `Authorization Code` + **`Refresh Token`** | ✅ Yes *(authorise it on the app)* |
| **Auth0** | *(implicit)* | ✅ Yes *(enable "Allow Offline Access" on the API)* |
| **GitLab** | *(implicit)* | ❌ No |

---

### 🟡 WSO2 Identity Server 7.x

> This is the classic "after 12hours the provider screen comes back" case: WSO2 **only issues
> a `refresh_token` when the grant is enabled**, and a brand-new application ships with
> **Code** only.

**1. Create the application**

**Console → Applications → New Application → Traditional Web Application**
(*Standard-Based → OpenID Connect*).

- *Name:* `K8Dash`.
- **Authorized redirect URLs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`
  *(exactly this one, no trailing slash, no query parameters)*.

**2. Enable the grant types** ⚠️ **key step**

On the application's **Protocol** tab, under **Allowed grant types**, tick:

| Grant type | Tick |
|------------|:----:|
| **Code** | ✅ **Yes** (mandatory) |
| **Refresh Token** | ✅ **Yes** ← *without this the session will NOT renew* |
| Implicit | ❌ No |
| Password | ❌ No |
| Client Credentials | ❌ No |
| Device Code / JWT Bearer / SAML2 Bearer / IWA-NTLM | ❌ No |

Still on the **Protocol** tab:

- **Client authentication:** keep *Client secret basic* (confidential application).
- **PKCE → Mandatory:** you may **untick** it (K8Dash is a confidential client using a *client
  secret*, which already protects the code exchange). If your policy requires it, leave it
  ticked but **untick "Support for PKCE 'Plain' transform algorithm"**.
- **Access token → Type:** `JWT` (or whatever you use); **Access token expiry time:** e.g. `3600`.
- **Refresh token → Expiry time:** defaults to **86400 s (24h)**. If you want users to be able
  to stay away for several days and still not see the IdP screen, **raise it** (e.g. `604800` =
  7 days). Since K8Dash proactively refreshes it while you use the dashboard, 24h is plenty
  for day-to-day use.
- **Renew refresh token:** WSO2 **rotates** the `refresh_token` on every use. K8Dash supports
  this (it serialises renewals and always stores the latest one), so you can leave it enabled.

**3. Scopes and claims**

Under the application's **User Attributes**, add at least `email`, `username`/`sub` and, if you
plan to filter by groups, `groups` (or `roles`).

- WSO2 advertises `offline_access` in its discovery document, so **K8Dash requests it
  automatically**: there is no need to add it manually to the *Scopes* field.

**4. Copy the credentials**

On the **Protocol** tab, copy the **Client ID** and **Client Secret**.

**In K8Dash:**

| Field | Value |
|-------|-------|
| Issuer URL | `https://YOUR-WSO2:9443/oauth2/token` |
| Client ID | *(from the application)* |
| Client Secret | *(from the application)* |
| Scopes | `openid profile email` *(add `groups` if filtering by groups)* |
| Groups claim | `groups` |

> ⚠️ **WSO2's issuer is not the console URL.** Check it by opening
> `https://YOUR-WSO2:9443/oauth2/token/.well-known/openid-configuration` and copying **the exact
> value of the `"issuer"` field** from the JSON. On multi-tenant deployments it is usually
> `https://YOUR-WSO2:9443/t/YOUR-TENANT/oauth2/token`.

> 🔐 If your WSO2 uses a **self-signed certificate**, the K8Dash server must trust it (mount the
> CA into the container and add it to the system trust store); otherwise discovery fails with
> *"could not reach the provider"*.

### 🟣 Keycloak

1. In your *realm*, go to **Clients → Create client**.
   - *Client type:* **OpenID Connect**. *Client ID:* `k8dash`.
   - Enable **Client authentication** (confidential client) and **Standard flow**.
   - **Valid redirect URIs:** `https://YOUR-DOMAIN/api/auth/oidc/callback`.
2. On the **Credentials** tab, copy the **Client Secret**.
3. *(Groups, optional)* In **Client scopes** add/create a **Group Membership** *mapper* with
   *Token Claim Name* = `groups` (tick *Add to ID token*).

**Grant types:** **Standard flow** is enough; Keycloak hands out the `refresh_token` without
requesting `offline_access`. Leave **Implicit flow** and **Direct access grants** disabled.

**Renewal window:** the real limit is the realm's **SSO Session Idle** setting (*Realm settings
→ Sessions*, 30 min by default). Raise it if you want multi-day sessions, or enable **Offline
access** for a token that is independent of the SSO session.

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

**Grant types:** on the provider, **Allowed grant types** must include `authorization-code` and
**`refresh-token`**. Also tune **Token validity** → *Refresh Token validity* (`days=30` by
default) to match how long you want renewals to last.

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

**Grant types:** nothing to configure; the *Web application* type already enables the code
flow. Google returns the `refresh_token` thanks to the `access_type=offline` parameter that
**K8Dash sends automatically**.

> ℹ️ Google only returns the `refresh_token` the **first time** the user authorises the
> application. If you are troubleshooting and need a fresh one, revoke the access at
> [myaccount.google.com/permissions](https://myaccount.google.com/permissions) and sign in again.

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

**Grant types:** a *Web app* with a **Web**-type Redirect URI already uses the code flow.
Entra ID **requires the `offline_access` scope** to issue a `refresh_token`: **K8Dash adds it
automatically** once it detects it in the discovery document. Under **API permissions**, verify
that `openid`, `profile`, `email` and `offline_access` are granted (delegated *Microsoft Graph*
permissions).

> ⚠️ **Do not tick** "Access tokens" or "ID tokens" under *Authentication → Implicit grant*:
> that flow is deprecated and K8Dash does not use it.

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

**Grant types:** under **General → Grant type**, tick **Authorization Code** and
**Refresh Token**. In addition, under **Security → API → Authorization Servers → *(your
server)* → Scopes**, make sure **`offline_access`** is enabled, and that the applicable rule in
**Access Policies** allows the *Refresh Token* grant.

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

**Grant types:** under **Settings → Advanced Settings → Grant Types**, keep **Authorization
Code** and **Refresh Token** ticked. For the token to actually be issued, also enable **Allow
Offline Access** under **Applications → APIs → *(your API)* → Settings**.

**Rotation:** if you enable *Refresh Token Rotation*, K8Dash handles it transparently (it always
stores the latest token issued).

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

**Grant types:** GitLab uses the code flow and returns a `refresh_token` with no extra setup.
Keep the application marked as **Confidential**: K8Dash is a confidential client.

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

- Sessions expire after **12h** and are **renewed automatically** while you use the dashboard:
  in practice, they only close after 12h of **inactivity**.
- You can tune it with `K8DASH_SESSION_TTL` (e.g. `8h`, `30m`). The value `0` keeps the
  behaviour of earlier versions: sessions that **never expire**.
- The cookie is signed with HMAC-SHA256, is `HttpOnly` and `SameSite=Lax`, and is marked
  `Secure` over HTTPS.
- Every new browser will ask for credentials the first time.
- **In OIDC mode**, once the cookie expires the session is **rebuilt in the background** using
  the provider's `refresh_token`, so the user never sees the IdP screen again. See
  [Long-lived OIDC sessions](#-long-lived-oidc-sessions-refresh_token).

### Closing all sessions

In **Settings → Security and access** there is a **Close all sessions** button: it invalidates
at once every open session in any browser, device and dashboard replica. **Your current session
is preserved.**

Every other browser is forced to **sign in manually**: their session cookie and `refresh_token`
are invalidated and silent access is blocked, so they must go through the sign-in screen (and
through the IdP, which will ask for credentials again). See
[Forced re-authentication](#-forced-re-authentication-signing-out-and-revoking-for-real).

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

### 🚧 Error page when signing in with OIDC

When the OIDC flow **cannot even start** (K8Dash fails to fetch the IdP discovery when you
click "Continue with your identity provider"), instead of a raw JSON the dashboard shows an
**error page with its own look and feel**. All the content is **rendered on the server**, so it
displays fully even though the strict CSP blocks inline scripts. The page:

- Is shown in **Spanish or English**: the initial language is picked from the browser
  (`Accept-Language`), defaulting to **English**, and a small script **re-translates** the page
  to the language the user has saved in the dashboard (`localStorage`) if any (it may be empty
  before signing in). It uses the dark theme by default (respecting `prefers-color-scheme` and
  the saved theme if present).
- **Highlights the relevant error code**: the status returned by the IdP (e.g. `503`) when it
  is known, or the dashboard HTTP code (`502`/`503`) otherwise.
- Shows the configured **Issuer URL** and the **technical detail** of the error, with a button
  to **copy** all the information (useful to open a ticket) and another one to **try again**.

The typical message `no se pudo iniciar OIDC: discovery OIDC devolvió estado 503`
[could not start OIDC: OIDC discovery returned status 503] means that **the IdP itself**
responded with a `503` (down or under maintenance). The likely causes are listed on the page
itself and in [Troubleshooting](EN-Troubleshooting).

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
| *"no se pudo contactar con el proveedor"* [could not contact the provider] | The K8Dash server cannot reach the *issuer* (network/DNS/firewall) or *discovery* does not respond. With self-signed certificates, add the CA to the container trust store. |
| **After a few hours the "Continue with your identity provider" screen comes back** | The IdP is not issuing a `refresh_token`. **Enable the `Refresh Token` grant** on the IdP application (it is off by default in WSO2). Check the K8Dash logs for *"el proveedor no devolvió refresh_token"* [the provider did not return a refresh_token]. |
| *"el proveedor rechazó el refresh_token"* [the provider rejected the refresh_token] in the log | The `refresh_token` expired or was revoked at the IdP. Raise its lifetime in the provider (usually *Refresh token expiry time*, 24h by default) or the *SSO Session Idle* in Keycloak. |
| `invalid_scope` when signing in | The IdP advertises `offline_access` in its discovery document but has not authorised it for this client. Allow it on the application (Okta/Auth0), or disable renewal with `K8DASH_OIDC_REFRESH=0`. |
| Signed in automatically, cannot switch user | That is silent SSO: you still have a session at the IdP. Use **Sign out** in the dashboard: you will be asked for credentials again even if the IdP still holds your session. To disable it altogether, start with `K8DASH_OIDC_SILENT_LOGIN=0`. |
| *"Close all sessions" does not seem to kick anyone out* | Make sure the dashboard is up to date: in earlier versions silent SSO let the revoked browsers straight back in. They are now required to sign in **explicitly**. |
| Redirect loop on sign-in | Should not be possible (the silent attempt is consumed once per tab). If it happens, disable it with `K8DASH_OIDC_SILENT_LOGIN=0` and check that the IdP returns `error=login_required` for `prompt=none`. |

More help in [Troubleshooting](EN-Troubleshooting).

---

## Next steps

- Harden the server (CORS, headers, CSRF, sessions): [🛡️ Security](EN-Security).
- Serve the dashboard with HTTPS and your own domain: [Exposure with Ingress and TLS](EN-Ingress-Exposure).
- Complete checklist: [🚀 Production deployment](EN-Production-Deployment).
- Other interface preferences: [Dashboard settings](EN-Dashboard-Settings).
