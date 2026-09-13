# 🖥️ Guía de uso del dashboard

**🌐 Idioma:** Español · [English](EN-Dashboard-Guide)

Un recorrido por la interfaz de K8Dash. Se asume que ya lo tienes funcionando (si no, empieza
por el [Inicio rápido](Inicio-rapido)).

---

## La interfaz de un vistazo

- **Barra superior:** selector de **namespace** global, buscador, cambio de **tema
  claro/oscuro**, selector de **idioma** (español/inglés) y acceso a **Configuración**
  (icono de engranaje). Todas las opciones del panel se detallan en
  [Configuración del dashboard](Configuracion-Dashboard).
- **Menú lateral (sidebar):** navegación por categorías de recursos. En móvil se convierte en
  un panel deslizante.
- **Área principal:** tablas de recursos con búsqueda, filtrado y ordenación por columnas.
- **Panel de detalle (drawer):** al hacer clic en un recurso, se abre a la derecha con toda su
  información.

> Los datos se **auto-refrescan cada 10 segundos**. También puedes usar el buscador para
> filtrar cualquier tabla al instante.

---

## Primer contacto: la pantalla de bienvenida

La **primera vez** que abres K8Dash aparece una pantalla de bienvenida para **elegir idioma**.
Tu elección se guarda en el navegador; puedes cambiarla luego desde la barra superior.

---

## Selector de namespace

En la parte superior tienes el **selector de namespace**. Afecta a todas las vistas de recursos
con ámbito de namespace (pods, deployments, services, etc.). Elige *todos* para ver el cluster
completo o un namespace concreto para centrarte en él.

---

## Resumen del cluster (Overview)

La página de inicio muestra:

- **Tarjetas de métricas:** uso real de **CPU y memoria** (requiere `metrics-server`), número
  de nodos, pods y conteo de todos los workloads.
- **Gráficas de tendencias** de CPU, memoria y pods a lo largo del tiempo.
- **Estado de los nodos** del cluster.

> Si no ves las métricas de CPU/memoria, probablemente falte `metrics-server` en el cluster.
> El resto del dashboard funciona igual. Ver [Requisitos previos](Requisitos-previos).

---

## Navegación por recursos

El menú lateral agrupa los recursos en categorías:

### General
- **Nodos:** capacidad, estado y detalle de cada nodo.
- **Eventos:** eventos recientes del cluster.

### Workloads
- **Pods, Deployments, StatefulSets, DaemonSets, ReplicaSets, Jobs, CronJobs** y
  **PodDisruptionBudgets.**

### Red
- **Services, Ingresses, Endpoints, Gateways y GatewayClasses** (Gateway API).

### Configuración y almacenamiento
- **ConfigMaps, Secrets, PersistentVolumes, PVCs, StorageClasses** y
  **HorizontalPodAutoscalers.**

### Acceso (RBAC)
- **ServiceAccounts, Roles, RoleBindings, ClusterRoles** y **ClusterRoleBindings.**

### Helm
- **Releases** de Helm v3 instaladas en el cluster.

En cada tabla puedes **buscar**, **ordenar por columna** y hacer clic en una fila para abrir su
**panel de detalle**.

---

## Búsqueda: modo ampliado y modo preciso

El buscador de la barra superior (**Filtrar…**) filtra al instante la tabla de la sección
activa. Dispone de un **conmutador** (icono de diana 🎯 a la derecha del cuadro) que permite
elegir cómo se buscan las coincidencias:

- **Búsqueda ampliada** (por defecto): coincide con **cualquier atributo** del recurso (nombre,
  namespace, estado, imágenes, etiquetas, selectores, etc.). Es la más flexible, pero puede
  devolver resultados que solo mencionan el término en algún campo secundario de su
  configuración.
- **Búsqueda precisa** (conmutador activado, icono resaltado): filtra **solo por los atributos
  clave** del recurso: su **nombre** y su **namespace**. Ideal cuando conoces el nombre exacto
  (o parte de él) y no quieres "ruido".

> **Ejemplo:** en la sección de **Pods**, buscar `fermdez` en modo *ampliado* puede mostrar
> varios pods que incluyen esa palabra en algún atributo de su configuración. En modo *preciso*
> solo aparecerá el pod cuyo **nombre** la contiene (p. ej. `fermdez-dc64c575b-wzt5h`).

El modo elegido se **recuerda entre sesiones** en tu navegador: si activas la búsqueda precisa,
seguirá activa la próxima vez que abras el dashboard, hasta que vuelvas a cambiarla.

> También puedes combinar varios términos (todos deben coincidir) y **excluir** con un guion:
> `-Running` deja fuera lo que contenga "Running".

---

## Advertencias contextuales

Los eventos de tipo *Warning* recientes se **agrupan por objeto** y se muestran como
indicadores en las tablas de pods y workloads, para que detectes problemas de un vistazo sin
tener que abrir cada recurso.

---

## Panel de detalle

Al abrir un recurso verás, según su tipo:

- Metadatos, *labels* y *annotations*.
- **Eventos asociados** y **pods relacionados**.
- Condiciones y estado.
- Detalles específicos (listeners/rutas de Gateways, métricas de HPA, política de PDB, etc.).
- Botón para **ver/editar el manifiesto YAML** del recurso.

---

## Ver el YAML de cualquier recurso

Desde el panel de detalle puedes **ver y editar el manifiesto YAML** en tiempo real, incluso de
CRDs. Los cambios se guardan con control de concurrencia optimista (te avisa si alguien lo
modificó mientras editabas). Ver más en [Acciones interactivas](Acciones-interactivas).

---

## Instalar como aplicación (PWA)

K8Dash es una **PWA instalable**. En navegadores compatibles verás un botón/aviso para
instalarlo como aplicación en Windows, macOS, Linux, Android o iOS, con su propio icono y
funcionamiento a pantalla completa.

---

## Comprobar si hay una nueva versión

En la sección **"Información"** encontrarás los metadatos del proyecto y una **comprobación
automática de nuevas versiones**. Te indica si hay una actualización disponible y muestra los
cambios relevantes de esa versión.

---

## Siguiente paso

- Aprende a operar recursos (escalar, reiniciar, logs, terminal, port-forward...) en
  [Acciones interactivas](Acciones-interactivas).
