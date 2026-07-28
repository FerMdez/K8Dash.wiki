# ☸️ Despliegue en Kubernetes

**🌐 Idioma:** Español · [English](EN-Installation-Kubernetes)

Ejecuta K8Dash **dentro de tu cluster** para tenerlo siempre disponible. Un único manifiesto
crea todo lo necesario: un `Namespace`, un `ServiceAccount`, un `ClusterRole`/`ClusterRoleBinding`
con los permisos mínimos, un `Deployment` endurecido (rootless, FS de solo lectura, sin
capabilities) y un `Service`.

Cuando se ejecuta dentro del cluster, K8Dash usa automáticamente el `ServiceAccount` montado:
**no necesita `KUBECONFIG`**.

---

## Requisitos

- `kubectl` configurado y con permisos para crear namespaces, RBAC y deployments.
- Ver [Requisitos previos](Requisitos-previos).

---

## Paso 1 - Aplicar el manifiesto

Puedes aplicarlo directamente desde el repositorio público:

```bash
kubectl apply -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
```

O descargarlo primero para revisarlo/editarlo:

```bash
curl -LO https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
# (revisa/edita kubernetes.yaml a tu gusto)
kubectl apply -f kubernetes.yaml
```

El manifiesto despliega la imagen `fermdez96/k8dash:latest`.

## Paso 2 - Comprobar que arranca

```bash
kubectl -n k8dash get pods
kubectl -n k8dash rollout status deployment/k8dash
```

## Paso 3 - Acceder al dashboard

La forma más sencilla para probar es un `port-forward`:

```bash
kubectl -n k8dash port-forward svc/k8dash 8080:80
```

Abre el navegador en **http://localhost:8080**. 🎉

Para un acceso permanente y con dominio propio, expón el `Service` mediante un `Ingress`
(ver [Exposición con Ingress y TLS](Exposicion-Ingress)).

---

## Fijar una versión concreta

El manifiesto usa `fermdez96/k8dash:latest`. Para desplegar una versión concreta:

```bash
kubectl -n k8dash set image deployment/k8dash k8dash=fermdez96/k8dash:1.36.17
```

O edita la línea `image:` del `Deployment` en el manifiesto antes de aplicarlo.

---

## Actualizar a una nueva versión

Si usas `latest`, fuerza que el cluster vuelva a descargar la imagen:

```bash
kubectl -n k8dash rollout restart deployment/k8dash
```

Si usas un tag fijo, cambia la imagen al nuevo tag con `set image` (ver arriba).

---

## Permisos (RBAC) y seguridad

- K8Dash hereda **exactamente** los permisos del `ClusterRole` incluido en el manifiesto, que
  aplica el **principio de mínimo privilegio**.
- Si quieres restringir aún más (p. ej. impedir la edición de Secrets o manifiestos), **edita
  el `ClusterRole`** del manifiesto y quita los verbos `create`/`update`/`patch`/`delete` que
  no desees permitir.
- Para la [autenticación integrada](Autenticacion), K8Dash necesita permiso `create`/`update`
  sobre `secrets` en su propio namespace (ya incluido en el manifiesto).
- Añade una **`NetworkPolicy`** que restrinja qué orígenes pueden alcanzar el pod del
  dashboard.

> 🚀 Para un despliegue **de producción**, repasa la lista de comprobación completa (RBAC,
> HTTPS, endurecimiento y versionado) en
> **[Despliegue en producción](Despliegue-Produccion)**.

---

## Desinstalar

```bash
kubectl delete -f https://raw.githubusercontent.com/FerMdez/K8Dash/main/deploy/kubernetes.yaml
```

Esto elimina el namespace `k8dash` y todos sus recursos asociados.

---

## Siguiente paso

- Publica el dashboard con dominio y HTTPS: [Exposición con Ingress y TLS](Exposicion-Ingress).
- Protege el acceso: [Autenticación](Autenticacion).
- Lista de comprobación para producción: [🚀 Despliegue en producción](Despliegue-Produccion).
- ¿Problemas? [Solución de problemas](Solucion-de-Problemas).
