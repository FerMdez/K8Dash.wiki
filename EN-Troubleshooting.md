# 🩺 Troubleshooting

**🌐 Language:** [Español](Solucion-de-Problemas) · English

Common errors when installing or using K8Dash and how to fix them.

> ℹ️ The server emits its messages in Spanish; the error texts quoted below are shown with their
> English meaning in brackets.

---

## The dashboard does not load / I cannot connect to port 8080

- Check that the process/container is running:
  - Docker: `docker ps` and `docker logs -f k8dash`.
  - Kubernetes: `kubectl -n k8dash get pods` and `kubectl -n k8dash logs deploy/k8dash`.
- Verify that the **port** matches the one you exposed (`-p 8080:8080` in Docker,
  `port-forward` in Kubernetes) and `K8DASH_ADDR`.
- If you changed the port with `K8DASH_ADDR`, open that address in the browser.

---

## Error "falta el token anti-CSRF" [the anti-CSRF token is missing] or "el token anti-CSRF no coincide" [the anti-CSRF token does not match]

It appears when you press a button that modifies something (delete, scale, save...).

- **Most common cause:** the tab had been open for a long time and the token expired.
  **Reload the page** (`F5`) and repeat the action.
- If you use a **proxy** in front, make sure it is **not filtering cookies** or the
  `X-CSRF-Token` header. If your proxy limits the allowed headers, add it.
- If you browse through a **different URL** than usual (e.g. by IP instead of by domain), the
  cookie does not travel. Always use the same origin.
- As a last resort you can disable the check with `K8DASH_CSRF=off`, although it reduces
  protection (see [Security](EN-Security)).

---

## Error "origen no permitido para esta operación" [origin not allowed for this operation]

You have restricted `K8DASH_CORS_ORIGINS` and you are reaching the dashboard through a domain or
scheme that is not on the list.

- Check in the browser bar **exactly which URL** you are using.
- Add it to the list or browse through the configured domain:

```bash
export K8DASH_CORS_ORIGINS="https://dashboard.example.com, https://other.example.com"
```

---

## My session closes on its own / it keeps asking me to log in

- Sessions expire after **12h of inactivity** by default. Tune it with `K8DASH_SESSION_TTL`
  (e.g. `24h`, or `0` so they never expire).
- If it asks **on every reload**, the cookie is probably not being stored:
  - serve the dashboard behind **HTTPS**, or
  - check that your proxy is **not stripping** the `Set-Cookie` headers.
- If you alternate between the domain and the IP, each origin has its own cookies.

---

## The brute-force lockout affects all users at once

This happens when K8Dash is **behind a proxy** whose network has not been declared: every
attempt appears to come from the same IP (the proxy's).

Declare the network of your Ingress/load balancer:

```bash
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"
```

See [Security](EN-Security).

---

## The dashboard is not displayed inside an iframe

By default `X-Frame-Options: DENY` and a CSP with `frame-ancestors 'none'` are sent to prevent
*clickjacking* attacks. If you need to embed it in your internal portal:

```bash
export K8DASH_FRAME_OPTIONS="SAMEORIGIN"
export K8DASH_CSP="default-src 'self'; frame-ancestors 'self' https://your-portal.example.com"
```

---

## CPU/memory metrics are not shown

This is the most common case and it is **not a K8Dash bug**: `metrics-server` is missing from the
cluster.

```bash
kubectl get deployment metrics-server -n kube-system
```

If it is not there, install it (see [Prerequisites](EN-Prerequisites)). The rest of the dashboard
works normally even without metrics.

---

## Cluster connection error / "connection refused" (Docker)

This typically happens with **local** clusters (kind/minikube) whose API server is on
`127.0.0.1`: from inside the container, `127.0.0.1` is the container itself, not your host.

- **Linux:** run the container with `--network host` (and drop `-p 8080:8080`).
- **Docker Desktop (macOS/Windows):** in your kubeconfig, replace `127.0.0.1` with
  `host.docker.internal` in the `server` URL.

---

## "error loading kubeconfig" / it cannot find the credentials

- Make sure you have set `KUBECONFIG` and that the path is correct.
- With Docker, check that you **mounted** the file (`-v .../config:/kube/config:ro`) and that
  `KUBECONFIG` points to the path **inside** the container (`/kube/config`).
- Try from your terminal first: `kubectl get nodes`. If that fails, the problem is in the
  kubeconfig, not in K8Dash.

---

## "Forbidden" errors when viewing or modifying resources

K8Dash inherits **exactly** the permissions of the kubeconfig/ServiceAccount. A `Forbidden`
means **those credentials have no RBAC permission** for that operation.

- Outside the cluster: use a kubeconfig with more permissions.
- Inside the cluster: review the `ClusterRole`/`ClusterRoleBinding` of the
  [deployment manifest](EN-Installation-Kubernetes).

---

## "WebSocket connection failed" (logs, events or terminal do not work)

Live logs, events and the terminal use **WebSockets** (`/api/ws/...`). If you are behind a
proxy/Ingress:

- Make sure it **forwards the *Upgrade* header** and does not close idle connections too early
  (use generous timeouts).
- See the example with the correct *annotations* in
  [Exposure with Ingress and TLS](EN-Ingress-Exposure).

---

## An error page appears: "Could not reach the identity provider" (OIDC)

When access is configured with an **external provider (OIDC)** and you click
**"Continue with your identity provider"** (or during the automatic sign-in retry), K8Dash
needs to contact your IdP for discovery (`/.well-known/openid-configuration`). If that request
**fails**, you will see an error page with the dashboard's look and feel, in your language, that **highlights the error code** (for example `503`), shows the **Issuer URL** and the
**technical detail**, and offers a button to **copy** that information and another one to
**try again**.

> Access to the dashboard is **not broken**: the problem is in the communication with the IdP.

**Likely causes and how to fix them:**

- **The IdP is down or under maintenance** (`5xx` codes such as `502`/`503`). Wait for it to
  recover or check the provider status. A `503` almost always comes from the IdP itself.
- **The Issuer URL is wrong** or the discovery endpoint is not responding. In
  *Settings → Security & access*, check that the **Issuer URL** is exactly the provider base
  (without `/.well-known/...`) and open it in the browser to confirm it responds:

  ```bash
  curl -fsS https://your-idp.example.com/.well-known/openid-configuration | head
  ```

- **A network, DNS or firewall issue** between K8Dash and the IdP. From the pod/container:

  ```bash
  # Inside the cluster
  kubectl -n k8dash exec deploy/k8dash -- wget -qO- https://your-idp.example.com/.well-known/openid-configuration
  ```

  If name resolution fails, check the cluster DNS (CoreDNS) or add a `NetworkPolicy` allowing
  egress to the IdP.
- **Invalid or untrusted TLS certificate** on the IdP. Use a certificate issued by a
  recognised CA, or add the CA to the container trust store.

Use the copy button on the error page to include the detail in any support request. See also
[Authentication](EN-Authentication).

---

## I got locked out after enabling the login

If you forgot the password or your OIDC provider is not responding, start K8Dash with the
recovery variable to regain access **without login** and reconfigure it:

```bash
export K8DASH_AUTH_DISABLED=1
```

See [Configuration](EN-Configuration) and [Authentication](EN-Authentication).

---

## The session cookie is not kept / it logs me out

The session cookie is only marked as `Secure` over **HTTPS**. If you serve the dashboard over
HTTP behind a proxy that terminates TLS, make sure it forwards `X-Forwarded-Proto: https` to the
backend. In production, **always serve over HTTPS** (see [Ingress and TLS](EN-Ingress-Exposure)).

---

## The binary checksum does not match

Do not run that binary: the download may be corrupted or tampered with. Download it again from
the [official releases page](https://github.com/FerMdez/K8Dash/releases) and verify it again
following [Verify the binary integrity](EN-Verify-Integrity).

---

## Still having problems?

Check the [Frequently asked questions (FAQ)](EN-FAQ) or open an issue in the
[project repository](https://github.com/FerMdez/K8Dash/issues).
