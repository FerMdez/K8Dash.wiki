# ⚙️ Configuración (variables de entorno)

K8Dash se configura al **arrancar** mediante **variables de entorno**. No necesita ningún
fichero de configuración: todos los ajustes de arranque se controlan con las variables de esta
página.

> 🎛️ Las preferencias de la **interfaz** (tema, idioma, notificaciones, refresco...) y el
> **login** no se fijan aquí, sino dentro de la propia aplicación. Consulta
> [Configuración del dashboard](Configuracion-Dashboard) y [Autenticación](Autenticacion).

---

## Variables disponibles

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `KUBECONFIG` | - | Ruta(s) al `kubeconfig`. Admite varias rutas separadas por `;` (Windows) o `:` (Linux/macOS). |
| `K8DASH_ADDR` | `:8080` | Dirección y puerto de escucha del servidor HTTP. |
| `K8DASH_NAMESPACE` | *(autodetectado)* | Namespace donde persistir el Secret `k8dash-auth` de la autenticación. In-cluster se detecta del ServiceAccount. |
| `K8DASH_AUTH_DISABLED` | `false` | Si es `true`/`1`, **desactiva la autenticación** ignorando la configuración persistida. Mecanismo de recuperación si el administrador queda bloqueado. |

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

## Ejemplos por método de instalación

**Docker:**

```bash
docker run --rm -p 9090:9090 \
  -v ${HOME}/.kube/config:/kube/config:ro \
  -e KUBECONFIG=/kube/config \
  -e K8DASH_ADDR=:9090 \
  fermdez96/k8dash:latest
```

**Kubernetes** (edita las `env:` del `Deployment` en `deploy/kubernetes.yaml`):

```yaml
env:
  - name: K8DASH_ADDR
    value: ":8080"
```

**Binario:**

```bash
export KUBECONFIG=~/.kube/config
export K8DASH_ADDR=:8080
./k8dash
```
