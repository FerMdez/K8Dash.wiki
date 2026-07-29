# ❓ Frequently asked questions (FAQ)

**🌐 Language:** [Español](FAQ) · English

---

### What is K8Dash?

A lightweight web dashboard to observe and operate Kubernetes clusters from the browser. It is an
improved alternative to the official *Kubernetes Dashboard*, packaged as a single binary / tiny
Docker image.

### Do I need to install anything in the cluster?

Not necessarily. You can run it **outside** the cluster (with [Docker](EN-Installation-Docker) or
the [binary](EN-Installation-Binary)) pointing at your kubeconfig, or **inside** the cluster
([Kubernetes](EN-Installation-Kubernetes)). To see usage metrics it is advisable to have
`metrics-server`, but it is optional.

### What is the fastest way to try it?

With Docker in a single line; see the [Quick start](EN-Quick-Start).

### Which operating systems does it work on?

The server can run on Linux, Windows or macOS (multi-arch amd64/arm64 Docker image and Linux
binaries). The **web interface** works in any modern desktop or mobile browser, and it can be
**installed as a PWA** on Windows, macOS, Linux, Android and iOS.

### Is it available in English?

Yes. The interface is available in **Spanish and English**, with a language picker. This Wiki is
also published in both languages.

### Is it secure? Can I expose it to the Internet?

K8Dash inherits **exactly** the permissions of the kubeconfig/ServiceAccount it runs with. It
includes [optional authentication](EN-Authentication) (username/password or OIDC) with
brute-force protection, **anti-CSRF** protection, **security headers** (CSP, anti-clickjacking,
HSTS) and **configurable CORS** (see [Security](EN-Security)). **Do not expose it to the Internet
without enabling authentication and serving it behind [HTTPS](EN-Ingress-Exposure).**

### Do I have to change anything when upgrading to the latest version?

**No.** The defaults of the new security options reproduce the previous behaviour wherever doing
so poses no direct risk, so your installation will keep working the same. Even so, if you expose
the dashboard, it is worth reviewing the [production checklist](EN-Production-Deployment).

### Will my session close every 12 hours?

Only if you stop using the dashboard. Sessions are **renewed automatically** while you work, so
in practice they expire after 12 h of **inactivity**. You can change it with
`K8DASH_SESSION_TTL` (including `0` to go back to sessions that never expire).

With **OIDC login**, the session is additionally **rebuilt in the background** using the
provider's `refresh_token`, so you never see its sign-in screen again.

### With OIDC, after a few hours I get "Continue with your identity provider" again

Your IdP is not issuing a `refresh_token`. In the application you created at the provider,
**enable the `Refresh Token` grant type** alongside `Code` (it is
disabled by default, which is by far the most common cause).

The `offline_access` scope — required by Entra ID, WSO2, Okta and Auth0 — is added by K8Dash
**automatically** when the IdP advertises it in its discovery document, so there is nothing to
configure.

Step-by-step instructions for every provider are in
[Authentication](EN-Authentication#-grant-types-to-enable-in-the-idp).

### Will my scripts that call the API keep working with the anti-CSRF protection?

Yes. In the default mode (`auto`), the token is only required for requests coming from a
**browser**. Programmatic clients (`curl`, scripts, CI integrations) are unaffected. If you
enable `K8DASH_CSRF=on`, you will need to send the `X-CSRF-Token` header; there is a `curl`
example in [Security](EN-Security).

### How do I control what K8Dash can do in my cluster?

By limiting the **RBAC** of the kubeconfig or of the `ClusterRole` in the deployment manifest. If
you remove the write verbs (`create`/`update`/`delete`), K8Dash becomes read-only for those
resources.

### Can I view logs and open a terminal in the pods?

Yes: [real-time logs](EN-Interactive-Actions) (per pod or aggregated for a workload) and an
**interactive terminal** (`kubectl exec`) into each pod's container.

### Can I edit resources, not just view them?

Yes. You can scale, restart, delete, edit Secrets and **edit the YAML manifest** of almost any
resource (including CRDs), as long as your RBAC permissions allow it. See
[Interactive actions](EN-Interactive-Actions).

### Does it support Helm?

Yes, **Helm v3** releases: list, inspect (values, manifest, notes, history, resources),
**rollback** and **uninstall**.

### How do I change the default port?

With the `K8DASH_ADDR` variable (default `:8080`). See [Configuration](EN-Configuration).

### How do I upgrade to a new version?

- **Docker:** run `docker pull` again for the desired tag and restart the container.
- **Kubernetes:** `kubectl -n k8dash rollout restart deployment/k8dash` (if you use `latest`) or
  `set image` to a specific tag.
- **Binary:** download the new binary from the releases and replace it.

The dashboard's **"Information"** section warns you when a newer version is available.

### Can I pin a specific version?

Yes. Besides `latest`, every release publishes its semantic tag (`vX.Y.Z`). In production it is
advisable to **pin the version**.

### How do I verify that the downloaded binary is authentic?

By comparing its **SHA-256 checksum** with the release's `SHA256SUMS.txt` file. See
[Verify the binary integrity](EN-Verify-Integrity).

### I enabled the login and got locked out. What do I do?

Start with `K8DASH_AUTH_DISABLED=1` to regain access without login and reconfigure it. See
[Configuration](EN-Configuration).

### What licence does it have?

Creative Commons Attribution-NonCommercial-ShareAlike (**CC BY-NC-SA**).

### Where do I report a problem or a suggestion?

In the [project repository](https://github.com/FerMdez/K8Dash/issues).
