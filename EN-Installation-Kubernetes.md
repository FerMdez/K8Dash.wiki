# ☸️ Deploy on Kubernetes

**🌐 Language:** [Español](Instalacion-Kubernetes) · English

Run K8Dash **inside your cluster** to have it always available. A single manifest creates
everything you need: a `Namespace`, a `ServiceAccount`, a `ClusterRole`/`ClusterRoleBinding`
with the minimum permissions, a hardened `Deployment` (rootless, read-only FS, no capabilities)
and a `Service`.

When it runs inside the cluster, K8Dash automatically uses the mounted `ServiceAccount`:
**it does not need `KUBECONFIG`**.

---

## Requirements

- `kubectl` configured and with permissions to create namespaces, RBAC and deployments.
- See [Prerequisites](EN-Prerequisites).

---

## Step 1 - Apply the manifest

You can apply it straight from the public repository:

```bash
kubectl apply -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
```

Or download it first to review/edit it:

```bash
curl -LO https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
# (review/edit kubernetes.yaml to your liking)
kubectl apply -f kubernetes.yaml
```

The manifest deploys the `fermdez96/k8dash:latest` image.

## Step 2 - Check that it starts

```bash
kubectl -n k8dash get pods
kubectl -n k8dash rollout status deployment/k8dash
```

## Step 3 - Access the dashboard

The simplest way to try it is a `port-forward`:

```bash
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Open your browser at **http://localhost:8080**. 🎉

For permanent access with your own domain, expose the `Service` through an `Ingress`
(see [Exposure with Ingress and TLS](EN-Ingress-Exposure)).

---

## Pinning a specific version

The manifest uses `fermdez96/k8dash:latest`. To deploy a specific version:

```bash
kubectl -n k8dash set image deployment/k8dash k8dash=fermdez96/k8dash:1.36.17
```

Or edit the `image:` line of the `Deployment` in the manifest before applying it.

---

## Upgrading to a new version

If you use `latest`, force the cluster to pull the image again:

```bash
kubectl -n k8dash rollout restart deployment/k8dash
```

If you use a fixed tag, change the image to the new tag with `set image` (see above).

---

## Permissions (RBAC) and security

- K8Dash inherits **exactly** the permissions of the `ClusterRole` included in the manifest,
  which applies the **principle of least privilege**.
- If you want to restrict it further (e.g. to prevent editing Secrets or manifests), **edit the
  `ClusterRole`** in the manifest and remove the `create`/`update`/`patch`/`delete` verbs you do
  not want to allow.
- For the [built-in authentication](EN-Authentication), K8Dash needs `create`/`update`
  permission on `secrets` in its own namespace (already included in the manifest).
- Add a **`NetworkPolicy`** restricting which sources can reach the dashboard pod.

> 🚀 For a **production** rollout, review the complete checklist (RBAC, HTTPS, hardening and
> versioning) in **[Production deployment](EN-Production-Deployment)**.

---

## Uninstall

```bash
kubectl delete -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
```

This deletes the `k8dash` namespace and all of its associated resources.

---

## Next steps

- Publish the dashboard with a domain and HTTPS: [Exposure with Ingress and TLS](EN-Ingress-Exposure).
- Protect access: [Authentication](EN-Authentication).
- Production checklist: [🚀 Production deployment](EN-Production-Deployment).
- Having trouble? [Troubleshooting](EN-Troubleshooting).
