# 🩺 Solución de problemas

Errores comunes al instalar o usar K8Dash y cómo resolverlos.

---

## El dashboard no carga / no puedo conectar al puerto 8080

- Comprueba que el proceso/contenedor está corriendo:
  - Docker: `docker ps` y `docker logs -f k8dash`.
  - Kubernetes: `kubectl -n k8dash get pods` y `kubectl -n k8dash logs deploy/k8dash`.
- Verifica que el **puerto** coincide con el que expusiste (`-p 8080:8080` en Docker,
  `port-forward` en Kubernetes) y con `K8DASH_ADDR`.
- Si cambiaste el puerto con `K8DASH_ADDR`, abre esa dirección en el navegador.

---

## No se ven las métricas de CPU/memoria

Es lo más habitual y **no es un fallo de K8Dash**: falta `metrics-server` en el cluster.

```bash
kubectl get deployment metrics-server -n kube-system
```

Si no está, instálalo (ver [Requisitos previos](Requisitos-previos)). El resto del dashboard
funciona con normalidad aunque no haya métricas.

---

## Error de conexión con el cluster / "connection refused" (Docker)

Ocurre típicamente con clusters **locales** (kind/minikube) cuyo API server está en
`127.0.0.1`: desde dentro del contenedor, `127.0.0.1` es el propio contenedor, no tu host.

- **Linux:** ejecuta el contenedor con `--network host` (y quita `-p 8080:8080`).
- **Docker Desktop (macOS/Windows):** en tu kubeconfig, sustituye `127.0.0.1` por
  `host.docker.internal` en la URL del `server`.

---

## "error loading kubeconfig" / no encuentra las credenciales

- Asegúrate de haber definido `KUBECONFIG` y de que la ruta es correcta.
- Con Docker, comprueba que **montaste** el fichero (`-v .../config:/kube/config:ro`) y que
  `KUBECONFIG` apunta a la ruta **dentro** del contenedor (`/kube/config`).
- Prueba primero desde tu terminal: `kubectl get nodes`. Si eso falla, el problema está en el
  kubeconfig, no en K8Dash.

---

## Errores "Forbidden" al ver o modificar recursos

K8Dash hereda **exactamente** los permisos del kubeconfig/ServiceAccount. Un `Forbidden`
significa que **esas credenciales no tienen permiso RBAC** para esa operación.

- Fuera del cluster: usa un kubeconfig con más permisos.
- Dentro del cluster: revisa el `ClusterRole`/`ClusterRoleBinding` del
  [manifiesto de despliegue](Instalacion-Kubernetes).

---

## "WebSocket connection failed" (logs, eventos o terminal no funcionan)

Los logs en directo, los eventos y el terminal usan **WebSockets** (`/api/ws/...`). Si estás
detrás de un proxy/Ingress:

- Asegúrate de que **propaga la cabecera *Upgrade*** y no cierra conexiones ociosas demasiado
  pronto (usa timeouts amplios).
- Consulta el ejemplo con las *annotations* correctas en
  [Exposición con Ingress y TLS](Exposicion-Ingress).

---

## Me he quedado bloqueado tras activar el login

Si olvidaste la contraseña o tu proveedor OIDC no responde, arranca K8Dash con la variable de
recuperación para volver a acceder **sin login** y reconfigurar el acceso:

```bash
export K8DASH_AUTH_DISABLED=1
```

Ver [Configuración](Configuracion) y [Autenticación](Autenticacion).

---

## La cookie de sesión no se mantiene / me desloguea

La cookie de sesión solo se marca como `Secure` bajo **HTTPS**. Si sirves el dashboard por HTTP
detrás de un proxy que termina TLS, asegúrate de que reenvía `X-Forwarded-Proto: https` al
backend. En producción, **sirve siempre con HTTPS** (ver [Ingress y TLS](Exposicion-Ingress)).

---

## El checksum del binario no coincide

No ejecutes ese binario: la descarga puede estar corrupta o alterada. Descárgalo de nuevo desde
la [página oficial de releases](https://github.com/FerMdez/K8Dash/releases) y vuelve a
verificarlo siguiendo [Verificar la integridad del binario](Verificar-Integridad).

---

## ¿Sigues con problemas?

Revisa las [Preguntas frecuentes (FAQ)](FAQ) o abre una incidencia en el
[repositorio del proyecto](https://github.com/FerMdez/K8Dash/issues).
