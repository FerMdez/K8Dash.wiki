# 🧩 Acciones interactivas

**🌐 Idioma:** Español · [English](EN-Interactive-Actions)

Además de **visualizar** recursos, K8Dash te permite **operarlos** directamente desde el
navegador. Todas las acciones respetan los permisos (RBAC) del kubeconfig o ServiceAccount con
el que se ejecuta el dashboard: si no tienes permiso para una operación, no podrás realizarla.

> ⚠️ Muchas de estas acciones **modifican el cluster** (escalar, reiniciar, eliminar, editar).
> Úsalas con cuidado, especialmente en producción.

---

## Pods

- **Ver logs** en tiempo real (con selección de contenedor y timestamps).
- **Abrir un terminal interactivo** dentro del contenedor.
- **Eliminar** el pod.

### Logs en tiempo real

Desde un pod, abre la vista de **logs**. Se transmiten en directo vía WebSocket. Puedes elegir
el contenedor (si el pod tiene varios) y ver los *timestamps*.

También existen **logs agregados** de un workload completo (todos los pods de un Deployment o
StatefulSet a la vez), con opción de **streaming** o **descarga** en un solo fichero.

### Terminal interactivo

Abre un **terminal** (`kubectl exec`) contra el contenedor del pod, con un emulador VT100/ANSI
propio (colores, cursor, redimensionado) y una experiencia de TTY real. Ideal para depurar sin
salir del navegador.

---

## Deployments y StatefulSets

- **Escalar:** cambia el número de réplicas.
- **Reiniciar (rolling restart):** reinicia los pods de forma controlada, sin downtime.
- **Ver logs agregados** de todos sus pods.
- **Eliminar.**

## DaemonSets

- **Reiniciar** y **eliminar.**

## ReplicaSets

- **Escalar** y **eliminar.**
- **Prune masivo:** elimina de una vez los ReplicaSets antiguos/no usados que dejan atrás los
  rolling updates.

## Jobs y CronJobs

- **Jobs:** eliminar.
- **CronJobs:** suspender/reanudar, **disparar (trigger) manualmente** una ejecución y
  eliminar. Se muestra el cálculo de la **próxima ejecución** según la expresión cron.

## PodDisruptionBudgets

- **Eliminar**, con visualización de la política (minAvailable/maxUnavailable), pods
  sanos/deseados, interrupciones permitidas y estado de salud.

---

## Secrets

- En el **listado** solo se muestran metadatos (tipo y nº de claves): los valores nunca se
  exponen por defecto.
- Al abrir un Secret concreto puedes **ver y editar sus valores** en tiempo real.

> La edición de Secrets es una **operación de escritura** que requiere los permisos RBAC
> correspondientes.

---

## Editor de manifiestos YAML

Desde el panel de detalle de casi cualquier recurso (incluidos CRDs) puedes:

1. **Ver** el manifiesto YAML completo.
2. **Editarlo** en el editor integrado.
3. **Guardar** los cambios, con **control de concurrencia optimista**: si alguien modificó el
   recurso mientras editabas, K8Dash te avisa para que no sobrescribas cambios ajenos.
4. **Recargar** el manifiesto desde el cluster.

---

## Gestión de releases de Helm v3

Para las releases de Helm instaladas en el cluster puedes:

- **Listar** e **inspeccionar**: valores, manifiesto, notas, historial y recursos.
- **Rollback** a una revisión anterior.
- **Desinstalar** por completo.

---

## Port forwarding integrado

Reenvía un puerto de un **pod** o **service** hacia tu navegador a través del propio dashboard.
Funciona en cualquier despliegue (on-premise, Docker o dentro del cluster con varias réplicas
tras un balanceador). Ofrece dos modos:

- **Proxy HTTP/WebSocket:** para aplicaciones web. Abre directamente la aplicación destino en el
  navegador bajo el prefijo del proxy.
- **Túnel TCP crudo (WebSocket):** para protocolos **no HTTP** (bases de datos, Redis, gRPC...),
  utilizable con un cliente que hable ese WebSocket.

### Cómo crear un reenvío

1. Ve a la sección de **Port forwarding** (o desde el detalle de un pod/service).
2. Indica el **recurso**, el **puerto** de destino y el modo (HTTP o TCP).
3. Crea la sesión: aparecerá en la lista de sesiones activas.
4. Ábrela (proxy HTTP) o conéctate a ella (túnel TCP). **Detén** la sesión cuando termines.

> ⚠️ El port-forward, el terminal y las acciones de Helm (rollback/desinstalación) permiten
> interactuar directamente con las cargas de trabajo: concédelos solo a operadores de confianza.

---

## Namespaces

- **Eliminar** un namespace completo (¡con precaución!).

---

## ¿Algo no responde?

Consulta [Solución de problemas](Solucion-de-Problemas).
