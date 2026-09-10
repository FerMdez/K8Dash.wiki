# ✨ Características

**🌐 Idioma:** Español · [English](EN-Features)

K8Dash reúne, en un único binario ligero, todo lo que necesitas para observar y operar tu
cluster de Kubernetes desde el navegador.

---

## 📊 Visión general del cluster

- **Resumen del cluster** con tarjetas de métricas (CPU/memoria reales vía `metrics-server`),
  estado de nodos, pods y conteo de todos los workloads.
- **Gráficas de tendencias en tiempo real**: un recolector en segundo plano acumula un
  histórico de CPU, memoria y pods, de modo que las gráficas muestran datos aunque nadie
  tuviera el dashboard abierto al arrancar.

## 🧭 Visualización completa de recursos

- **General:** Nodos y Eventos.
- **Workloads:** Pods, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, CronJobs y
  PodDisruptionBudgets.
- **Red:** Services, Ingresses, Endpoints, Gateways y GatewayClasses (Gateway API).
- **Configuración y almacenamiento:** ConfigMaps, Secrets, PersistentVolumes, PVCs,
  StorageClasses y HorizontalPodAutoscalers.
- **Acceso (RBAC):** ServiceAccounts, Roles, RoleBindings, ClusterRoles y ClusterRoleBindings.
- **Helm:** releases v3 instaladas en el cluster.

Cada recurso dispone de una **vista de detalle enriquecida** (panel lateral) con eventos
asociados, pods relacionados, condiciones y métricas.

## ⚡ Acciones interactivas

- **Pods:** ver logs, abrir terminal, eliminar.
- **Deployments/StatefulSets:** escalar, reiniciar (rolling restart), ver logs agregados, eliminar.
- **DaemonSets:** reiniciar, eliminar.
- **ReplicaSets:** escalar, eliminar y *prune* masivo de los antiguos.
- **Jobs:** eliminar. **CronJobs:** suspender/reanudar, disparar manualmente y eliminar.
- **Secrets:** editar valores en tiempo real.
- **Helm:** inspeccionar valores/manifiesto/notas/historial, hacer *rollback* y desinstalar.

## 🔧 Herramientas integradas

- **Editor de manifiestos YAML** en tiempo real para cualquier recurso (incluidos CRDs), con
  control de concurrencia optimista.
- **Logs en tiempo real** vía WebSocket, por pod o agregados de un workload completo.
- **Terminal interactivo** (`kubectl exec`) contra el contenedor de cada pod.
- **Port forwarding integrado** con proxy HTTP/WebSocket y túnel TCP crudo, funcionando
  incluso con varias réplicas del dashboard tras un balanceador.
- **Advertencias contextuales:** los eventos *Warning* recientes se agrupan por objeto y se
  muestran como indicadores en las tablas.

## 🎨 Experiencia de usuario

- **Tema claro/oscuro**, búsqueda/filtrado instantáneo, ordenación por columnas y
  auto-refresco cada 10 s.
- **Internacionalización (i18n):** interfaz en **español e inglés**, con selector de idioma.
- **Selector de namespace** global.
- **Diseño totalmente responsive:** en móvil las tablas se transforman en tarjetas, el sidebar
  se vuelve un panel deslizante y los modales ocupan la pantalla.
- **PWA instalable** en Windows, macOS, Linux, Android e iOS.
- Sección **"Información"** con comprobación automática de nuevas versiones.

## 🔐 Seguridad

- **Autenticación integrada opcional:** usuario/contraseña (PBKDF2-HMAC-SHA256) —con
  **verificación en dos pasos (2FA)** opcional vía TOTP (Google/Microsoft Authenticator) y
  **códigos de respaldo**— u OIDC/OAuth2 con proveedor externo (con verificación de la firma del
  `id_token` contra el JWKS), protección contra fuerza bruta **por IP y por cuenta**, sesiones
  con caducidad y renovación automática, y **revocación global** de todas las sesiones abiertas.
- **Endurecimiento del servidor configurable:** política **CORS** a medida (orígenes,
  métodos y cabeceras), **cabeceras de seguridad** (CSP, `X-Frame-Options`, `nosniff`,
  HSTS, `Referrer-Policy`, `Permissions-Policy`), **proxies de confianza** para las
  cabeceras `X-Forwarded-*` y protección **anti-CSRF** en todas las operaciones de
  escritura. Ver [Seguridad](Seguridad).
- **Contenedor endurecido:** imagen `distroless` sin shell, ejecutada como usuario no-root,
  con sistema de ficheros de solo lectura.
- K8Dash hereda **exactamente** los permisos del kubeconfig o ServiceAccount con el que se ejecuta.

---

¿Quieres verlo en acción? Sigue el [Inicio rápido](Inicio-rapido) o consulta la
[Guía de uso del dashboard](Uso-del-Dashboard).
