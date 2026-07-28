# 🌐 Exposure with Ingress and TLS

**🌐 Language:** [Español](Exposicion-Ingress) · English

When you deploy K8Dash [inside the cluster](EN-Installation-Kubernetes), you usually want to
reach it with **your own domain and HTTPS**, instead of using `port-forward`. This is done with
an `Ingress` resource.

> 🔒 **Before exposing it**, enable [authentication](EN-Authentication). Do not publish the
> dashboard on the Internet without an access layer.

> 🚀 If this exposure is for a **production** environment, review the full checklist first:
> **[Production deployment](EN-Production-Deployment)**.

---

## Requirements

- An **Ingress Controller** installed in the cluster (for example
  [ingress-nginx](https://kubernetes.github.io/ingress-nginx/) or Traefik).
- A **domain** pointing at the Ingress Controller IP.
- *(Recommended)* [cert-manager](https://cert-manager.io/) for automatic TLS certificates with
  Let's Encrypt.

---

## Ingress example (ingress-nginx)

The deployment manifest includes a sample `Ingress` (commented out). Below is a version ready to
adapt:

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: k8dash
  namespace: k8dash
  annotations:
    # Generous timeouts and WebSocket support for logs/events and the interactive terminal.
    nginx.ingress.kubernetes.io/proxy-read-timeout: "3600"
    nginx.ingress.kubernetes.io/proxy-send-timeout: "3600"
    # (With cert-manager) issue the certificate automatically:
    cert-manager.io/cluster-issuer: "letsencrypt-prod"
spec:
  ingressClassName: nginx
  tls:
    - hosts:
        - dashboard.example.com
      secretName: k8dash-tls
  rules:
    - host: dashboard.example.com
      http:
        paths:
          - path: /
            pathType: Prefix
            backend:
              service:
                name: k8dash
                port:
                  number: 80
```

Apply it with:

```bash
kubectl apply -f ingress-k8dash.yaml
```

And browse to **https://dashboard.example.com**.

---

## Key points

> [!IMPORTANT]
> Log/event streaming and the interactive terminal use **WebSockets** (`/api/ws/...` routes). If
> the proxy/Ingress does not forward the *Upgrade* header or closes idle connections too early,
> you will see *"WebSocket connection failed"* in the browser. That is why the example includes
> generous timeouts.

- **HTTPS is mandatory in production:** only over HTTPS is the session cookie marked as
  `Secure`. If you terminate TLS at the Ingress, make sure it forwards the
  `X-Forwarded-Proto: https` header to the backend.
- **Other controllers (Traefik, HAProxy...):** adapt the *annotations* to your controller,
  keeping the timeouts and WebSocket support.
- **Declare your Ingress as a trusted proxy:** set `K8DASH_TRUSTED_PROXIES` to the controller's
  network so that `X-Forwarded-*` headers are honoured (see [Security](EN-Security)).
- **Restrict CORS to your domain** with `K8DASH_CORS_ORIGINS` once you have the final host.

---

## Simple alternative: `port-forward`

If you only need occasional access, no Ingress is required:

```bash
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Open **http://localhost:8080**.

---

## Next step

- Complete production checklist: [🚀 Production deployment](EN-Production-Deployment).
- Harden the server: [🛡️ Security](EN-Security).
- WebSockets failing? [🩺 Troubleshooting](EN-Troubleshooting).
