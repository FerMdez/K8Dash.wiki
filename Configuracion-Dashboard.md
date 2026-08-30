# 🎛️ Configuración del dashboard

**🌐 Idioma:** Español · [English](EN-Dashboard-Settings)

Además de las [variables de entorno](Configuracion) (que se fijan al arrancar), K8Dash ofrece
un panel de **Configuración** dentro de la propia interfaz, con preferencias que puedes cambiar
en caliente. Se accede desde el **icono de engranaje** de la barra superior.

> ℹ️ **¿Dónde se guarda cada cosa?**
> - Las **preferencias de la interfaz** (idioma, tema, densidad, notificaciones...) se guardan en
>   el **navegador** (`localStorage`): son personales de cada usuario/dispositivo.
> - La **Seguridad y acceso** (autenticación) se guarda en el **servidor** (un Secret de
>   Kubernetes `k8dash-auth`): es global para todo el dashboard. Ver [Autenticación](Autenticacion).

El panel está dividido en secciones. A continuación se describe **cada opción**.

---

## 🖊️ Personalización

| Opción | Qué hace |
|--------|----------|
| **Idioma** | Idioma de la interfaz (**Español** / **English**). Se recuerda de forma permanente en este navegador. |

---

## 🔄 Datos y actualización

| Opción | Qué hace |
|--------|----------|
| **Refresco automático de la vista** | Actualiza en segundo plano la tabla o vista que estás mirando (pods, deployments, nodos...). Activado por defecto (cada ~10 s). |
| **Pausar el refresco ahora** | Detiene **temporalmente** el refresco sin cambiar la configuración. Útil para revisar una lista con calma. Se recuerda hasta que lo reanudes. Depende de que el refresco automático esté activado. |

---

## 🎨 Apariencia

| Opción | Qué hace |
|--------|----------|
| **Tema** | **Oscuro**, **Claro** o **según el sistema operativo**. |
| **Tamaño de fuente** | Tamaño base del texto de la interfaz (12-18 px). |
| **Densidad de tablas** | Espaciado de filas y elementos: **Compacta**, normal o cómoda. |

---

## 🎚️ Comportamiento

| Opción | Qué hace |
|--------|----------|
| **Confirmar acciones destructivas** | Pide confirmación antes de **eliminar o reiniciar** recursos. Recomendable dejarlo activado. |
| **Recordar última vista** | Al volver a abrir el dashboard, muestra la última sección que estabas viendo. |
| **Recordar namespaces** | Mantiene el filtro de namespaces entre sesiones. |
| **Tiempos relativos** | Muestra `3m`, `2h`... en lugar de fechas absolutas. |

---

## 📊 Contenido

| Opción | Qué hace |
|--------|----------|
| **Puntos de tendencia** | Nº de muestras que se dibujan en los gráficos del resumen (10-100). |
| **Líneas iniciales de logs** | Cuántas líneas mostrar al abrir los logs de un pod (50-2000). |

---

## 🔔 Notificaciones

K8Dash puede avisarte cuando un recurso del cluster deja de estar disponible. Requiere activar
el **permiso de notificaciones** (interruptor maestro). Funciona en Android, Windows, iOS,
macOS y Linux (en iOS/iPadOS, instala antes la app como [PWA](Uso-del-Dashboard)).

### Canales de entrega

| Opción | Qué hace |
|--------|----------|
| **Pancarta en la interfaz** | Muestra el aviso dentro del dashboard (abajo a la derecha) mientras lo tienes abierto. Al pulsarla, te lleva al recurso afectado. |
| **Notificaciones del sistema (Push)** | Muestra el aviso como notificación del sistema operativo, incluso con el dashboard en segundo plano. Requiere permiso del navegador. |

### Qué recursos vigilar

Activa/desactiva de forma independiente los avisos para: **Pods** (CrashLoopBackOff, Error,
OOMKilled, ImagePullBackOff...), **Deployments**, **StatefulSets**, **DaemonSets**, **Services**
(sin endpoints), **Nodos** (NotReady) y **Actualizaciones de K8Dash** (nueva versión disponible).

### Opciones adicionales

| Opción | Qué hace |
|--------|----------|
| **Avisar de recuperaciones** | Notifica también cuando un recurso vuelve a estar disponible. |
| **Frecuencia del monitor de alertas** | Cada cuántos segundos el monitor revisa los recursos en segundo plano (10-300 s). No afecta al refresco de la vista. |
| **Mantener hasta cerrar (Push)** | La notificación push permanece visible hasta que la cierras. |
| **Silenciosas (Push)** | Notificaciones push sin sonido ni vibración. |

---

## 🔒 Seguridad y acceso

Aquí se configura el **login opcional** del dashboard (usuario/contraseña u OIDC). Por su
importancia y extensión, tiene su propia página:

👉 **[Autenticación (login opcional)](Autenticacion)**

> ⚠️ **Guardado manual.** A diferencia del resto de la configuración (que se aplica al
> instante), los cambios de **Seguridad y acceso** **no se guardan automáticamente**: por
> tratarse de una configuración crítica de acceso, debes editar los campos y pulsar
> **«Guardar configuración»** al final del apartado para aplicarlos. Mientras haya cambios
> pendientes, aparece el distintivo **«Cambios sin guardar»** junto al botón. Si un guardado
> no se aplica, el motivo (por ejemplo, falta la **contraseña actual**) se muestra junto al
> propio botón.
>
> ℹ️ **Varias réplicas.** La configuración de acceso se guarda en un Secret de Kubernetes
> (`k8dash-auth`), compartido por todas las réplicas del dashboard. Cada pod mantiene una
> caché breve y la refresca desde el Secret, de modo que un cambio guardado en un pod se
> propaga al resto en pocos segundos. Tras pulsar «Guardar configuración», el dashboard
> vuelve a leer el estado **forzando la relectura**, por lo que verás el valor recién
> guardado aunque el balanceador te atienda desde otra réplica.

---

## ♻️ Restablecer

El panel incluye un botón para **restablecer todas las preferencias** de la interfaz a sus
valores por defecto. Esto **no** afecta a la configuración de Seguridad y acceso (que vive en
el servidor).

---

## Siguiente paso

- Configura el acceso: [Autenticación (login opcional)](Autenticacion).
- Variables de entorno (arranque): [Configuración](Configuracion).
