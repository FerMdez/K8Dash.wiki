# 🩺 Solución de problemas

**🌐 Idioma:** Español · [English](EN-Troubleshooting)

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

## Error "falta el token anti-CSRF" o "el token anti-CSRF no coincide"

Aparece al pulsar un botón que modifica algo (eliminar, escalar, guardar...).

- **Causa más común:** la pestaña llevaba mucho tiempo abierta y el token caducó.
  **Recarga la página** (`F5`) y repite la acción.
- Si usas un **proxy** delante, asegúrate de que **no está filtrando cookies** ni la
  cabecera `X-CSRF-Token`. Si tu proxy limita las cabeceras permitidas, añádela.
- Si accedes por una **URL distinta** a la habitual (p. ej. por IP en lugar de por el
  dominio), la cookie no viaja. Usa siempre el mismo origen.
- Como último recurso puedes desactivar la comprobación con `K8DASH_CSRF=off`, aunque
  reduce la protección (ver [Seguridad](Seguridad)).

---

## Error "origen no permitido para esta operación"

Has restringido `K8DASH_CORS_ORIGINS` y estás accediendo al dashboard por un dominio o
esquema que no está en la lista.

- Comprueba en la barra del navegador **por qué URL exacta** estás entrando.
- Añádela a la lista o accede por el dominio configurado:

```bash
export K8DASH_CORS_ORIGINS="https://dashboard.example.com, https://otro.example.com"
```

---

## Mi sesión se cierra sola / me pide login constantemente

- Las sesiones caducan tras **12 h de inactividad** por defecto. Ajústalo con
  `K8DASH_SESSION_TTL` (p. ej. `24h`, o `0` para que no caduquen).
- Si te lo pide **en cada recarga**, probablemente la cookie no se esté guardando:
  - Sirve el dashboard tras **HTTPS**, o
  - comprueba que tu proxy **no está eliminando** las cabeceras `Set-Cookie`.
- Si accedes alternando entre el dominio y la IP, cada origen tiene sus propias cookies.

---

## El bloqueo por fuerza bruta afecta a todos los usuarios a la vez

Sucede cuando K8Dash está **detrás de un proxy** cuya red no ha sido declarada: todos los
intentos parecen venir de la misma IP (la del proxy).

Declara la red de tu Ingress/balanceador:

```bash
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"
```

Ver [Seguridad](Seguridad).

---

## El dashboard no se muestra dentro de un iframe

Por defecto se envía `X-Frame-Options: DENY` y una CSP con `frame-ancestors 'none'` para
evitar ataques de *clickjacking*. Si necesitas incrustarlo en tu portal interno:

```bash
export K8DASH_FRAME_OPTIONS="SAMEORIGIN"
export K8DASH_CSP="default-src 'self'; frame-ancestors 'self' https://tu-portal.example.com"
```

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

## Aparece una página de error "No se pudo conectar con el proveedor de identidad" (OIDC)

Cuando el acceso está configurado con un **proveedor externo (OIDC)** y pulsas
**«Continuar con el proveedor de identidad»** (o durante el reintento automático de inicio
de sesión), K8Dash necesita contactar con tu IdP para el *discovery*
(`/.well-known/openid-configuration`). Si esa petición **falla**, verás una página de error
con el aspecto del dashboard, en tu idioma, que **destaca el código del error** (por
ejemplo `503`), muestra el **Issuer URL** y el **detalle técnico**, y ofrece un botón para
**copiar** esa información y otro para **reintentar**.

> El acceso al dashboard **no está roto**: el problema está en la comunicación con el IdP.

**Causas probables y cómo resolverlas:**

- **El IdP está caído o en mantenimiento** (códigos `5xx` como `502`/`503`). Espera a que se
  restablezca o revisa el estado del proveedor. Un `503` casi siempre viene del propio IdP.
- **La Issuer URL es incorrecta** o el endpoint de *discovery* no responde. Comprueba en
  *Configuración → Seguridad y acceso* que la **Issuer URL** es exactamente la base del
  proveedor (sin `/.well-known/...`) y ábrela en el navegador para confirmar que responde:

  ```bash
  curl -fsS https://tu-idp.example.com/.well-known/openid-configuration | head
  ```

- **Problema de red, DNS o firewall** entre K8Dash y el IdP. Desde el propio pod/contenedor:

  ```bash
  # Dentro del cluster
  kubectl -n k8dash exec deploy/k8dash -- wget -qO- https://tu-idp.example.com/.well-known/openid-configuration
  ```

  Si falla la resolución de nombres, revisa el DNS del cluster (CoreDNS) o añade una
  `NetworkPolicy` que permita la salida hacia el IdP.
- **Certificado TLS no válido o no de confianza** en el IdP. Usa un certificado emitido por
  una CA reconocida, o añade la CA al almacén de confianza del contenedor.

Copia el detalle con el botón de la página de error para incluirlo en cualquier consulta o
incidencia. Ver también [Autenticación](Autenticacion).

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
