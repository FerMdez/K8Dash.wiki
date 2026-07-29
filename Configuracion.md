# ⚙️ Configuración (variables de entorno)

**🌐 Idioma:** Español · [English](EN-Configuration)

K8Dash se configura al **arrancar** mediante **variables de entorno**. No necesita ningún
fichero de configuración: todos los ajustes de arranque se controlan con las variables de esta
página.

> 🎛️ Las preferencias de la **interfaz** (tema, idioma, notificaciones, refresco...) y el
> **login** no se fijan aquí, sino dentro de la propia aplicación. Consulta
> [Configuración del dashboard](Configuracion-Dashboard) y [Autenticación](Autenticacion).

---

## Variables disponibles

### Generales

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `KUBECONFIG` | - | Ruta(s) al `kubeconfig`. Admite varias rutas separadas por `;` (Windows) o `:` (Linux/macOS). |
| `K8DASH_ADDR` | `:8080` | Dirección y puerto de escucha del servidor HTTP. |
| `K8DASH_NAMESPACE` | *(autodetectado)* | Namespace donde persistir el Secret `k8dash-auth` de la autenticación. In-cluster se detecta del ServiceAccount. |
| `K8DASH_AUTH_DISABLED` | `false` | Si es `true`/`1`, **desactiva la autenticación** ignorando la configuración persistida. Mecanismo de recuperación si el administrador queda bloqueado. |

### Seguridad

Estas variables permiten endurecer el servidor. Se explican en detalle en
[🛡️ Seguridad](Seguridad).

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_CORS_ORIGINS` | `*` | Orígenes permitidos (`Access-Control-Allow-Origin`). `*` o lista separada por comas. |
| `K8DASH_CORS_METHODS` | `GET, POST, PUT, DELETE, OPTIONS` | Métodos permitidos (`Access-Control-Allow-Methods`). |
| `K8DASH_CORS_HEADERS` | `Content-Type, Authorization` | Cabeceras permitidas (`Access-Control-Allow-Headers`). |
| `K8DASH_CORS_CREDENTIALS` | `false` | Añade `Access-Control-Allow-Credentials: true`. Requiere lista explícita de orígenes. |
| `K8DASH_CORS_MAX_AGE` | - | Segundos de caché del *preflight* (`Access-Control-Max-Age`). |
| `K8DASH_CSP` | *(política estricta)* | `Content-Security-Policy`. `off` para desactivarla. |
| `K8DASH_FRAME_OPTIONS` | `DENY` | `X-Frame-Options` (anti-clickjacking). |
| `K8DASH_HSTS` | `max-age=31536000; includeSubDomains` | `Strict-Transport-Security` (solo se emite bajo HTTPS). |
| `K8DASH_REFERRER_POLICY` | `same-origin` | `Referrer-Policy`. |
| `K8DASH_PERMISSIONS_POLICY` | *(cámara/micro/geo off)* | `Permissions-Policy`. |
| `K8DASH_TRUSTED_PROXIES` | *(loopback + redes privadas)* | Redes cuyas cabeceras `X-Forwarded-*` se aceptan. Admite `all`, `none` o lista de CIDR/IP. |
| `K8DASH_CSRF` | `auto` | Protección anti-CSRF: `auto` (solo navegadores), `on` (siempre) u `off`. |
| `K8DASH_SESSION_TTL` | `12h` | Duración de la sesión con renovación automática. `0` = sin expiración. |
| `K8DASH_SETUP_TOKEN` | - | Si se define, la primera configuración de la autenticación exige este token. |
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | `false` | Permite un *issuer* OIDC sin TLS. No recomendado. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | `false` | Desactiva la verificación de la firma del `id_token`. No recomendado. |
| `K8DASH_OIDC_REFRESH` | `true` | Renovación de la sesión OIDC **en segundo plano** con el `refresh_token`. Evita que reaparezca la pantalla del proveedor al caducar la sesión. |
| `K8DASH_OIDC_REFRESH_TTL` | `168h` (7 días) | Tiempo que se conserva el `refresh_token`: margen máximo **sin entrar** antes de volver a pasar por el IdP. `0` = sin límite propio. |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Reintento **SSO silencioso** (`prompt=none`) antes de mostrar la pantalla de acceso. |

> ✅ **Al actualizar desde una versión anterior no tienes que cambiar nada**: los valores por
> defecto reproducen el comportamiento previo salvo donde ello supondría un riesgo directo.

---

## `KUBECONFIG` - cómo se conecta al cluster

Es la variable más importante cuando ejecutas K8Dash **fuera** del cluster (Docker o binario).
Indica dónde está el fichero de credenciales de acceso a Kubernetes.

**Linux/macOS:**

```bash
export KUBECONFIG=~/.kube/config
```

**Varios kubeconfig a la vez** (se fusionan):

```bash
# Linux/macOS  (separador ":")
export KUBECONFIG=~/.kube/config:~/.kube/otro-cluster

# Windows      (separador ";")
$env:KUBECONFIG = "C:\Users\Tu\.kube\config;C:\Users\Tu\.kube\otro"
```

> **Orden de resolución si no defines `KUBECONFIG`:**
> 1. Configuración *in-cluster* (cuando K8Dash corre dentro de un pod).
> 2. `~/.kube/config` como último recurso.

---

## `K8DASH_ADDR` - puerto y dirección de escucha

Cambia el puerto por defecto (`8080`):

```bash
export K8DASH_ADDR=":9090"          # escucha en todas las interfaces, puerto 9090
export K8DASH_ADDR="127.0.0.1:8080" # escucha solo en localhost
```

Con Docker, recuerda mapear el puerto correspondiente con `-p`.

---

## `K8DASH_NAMESPACE` - dónde se guarda la configuración de login

Cuando activas la [autenticación integrada](Autenticacion), K8Dash guarda su configuración en
un Secret de Kubernetes llamado `k8dash-auth`. Esta variable indica en qué namespace crearlo.

- **Dentro del cluster:** se detecta automáticamente del ServiceAccount del pod.
- **Fuera del cluster:** si no se indica, se usa el namespace por defecto de tu kubeconfig.

---

## `K8DASH_AUTH_DISABLED` - desactivar el login (recuperación)

Es un **mecanismo de emergencia**. Si activaste la autenticación y quedaste bloqueado (p. ej.
olvidaste la contraseña o el IdP falla), arranca K8Dash con:

```bash
export K8DASH_AUTH_DISABLED=1
```

El dashboard volverá a ser accesible **sin login**, ignorando la configuración persistida, para
que puedas reconfigurar el acceso. Vuelve a ponerla en `false` cuando termines.

---

## Variables de seguridad (resumen)

Estas variables permiten endurecer el dashboard. **No son obligatorias**: si no defines
ninguna, K8Dash se comporta como en versiones anteriores.

```bash
# Restringir qué webs pueden llamar a la API (recomendado en producción)
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"

# Declarar la red de tu Ingress para que se respeten las cabeceras X-Forwarded-*
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"

# Exigir siempre el token anti-CSRF en las operaciones de escritura
export K8DASH_CSRF=on

# Cerrar sesiones tras 8 h de inactividad (se renuevan solas mientras se usan)
export K8DASH_SESSION_TTL=8h

# Blindar la primera configuración del login
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

👉 Explicación completa de cada una, con ejemplos y casos de uso, en
[🛡️ Seguridad](Seguridad).

🚀 Para ver **todas** estas variables en su contexto, junto con el resto de recomendaciones
(HTTPS, RBAC, `NetworkPolicy`, versionado y verificación posterior), consulta
[**Despliegue en producción**](Despliegue-Produccion).

---

## Ejemplos por método de instalación

**Docker:**

```bash
docker run --rm -p 9090:9090 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  -e K8DASH_ADDR=:9090 \
  fermdez96/k8dash:latest
```

**Docker endurecido para producción:**

```bash
docker run -d -p 8080:8080 \
  -e K8DASH_CORS_ORIGINS="https://dashboard.example.com" \
  -e K8DASH_TRUSTED_PROXIES="172.18.0.0/16" \
  -e K8DASH_CSRF=on \
  -e K8DASH_SESSION_TTL=8h \
  fermdez96/k8dash:latest
```

**Kubernetes** (edita las `env:` del `Deployment` en `deploy/kubernetes.yaml`):

```yaml
env:
  - name: K8DASH_ADDR
    value: ":8080"
  # --- Endurecimiento recomendado en producción ---
  - name: K8DASH_CORS_ORIGINS
    value: "https://dashboard.example.com"
  - name: K8DASH_TRUSTED_PROXIES
    value: "10.42.0.0/16"        # la red de tu Ingress
  - name: K8DASH_CSRF
    value: "on"
  - name: K8DASH_SESSION_TTL
    value: "8h"
  # El token de configuración inicial conviene guardarlo en un Secret:
  # - name: K8DASH_SETUP_TOKEN
  #   valueFrom:
  #     secretKeyRef:
  #       name: k8dash-bootstrap
  #       key: setupToken
```

**Binario:**

```bash
export KUBECONFIG=~/.kube/config
export K8DASH_ADDR=:8080
./k8dash
```

---

## Comprobar la configuración aplicada

Al arrancar, K8Dash resume en el log la política de seguridad efectiva:

```
[k8dash] seguridad: CORS origins=https://dashboard.example.com
[k8dash] seguridad: proxies de confianza=1 redes
[k8dash] seguridad: protección anti-CSRF estricta (todas las mutaciones)
[k8dash] seguridad: duración de sesión=8h0m0s (con renovación automática)
```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```
