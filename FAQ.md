# ❓ Preguntas frecuentes (FAQ)

**🌐 Idioma:** Español · [English](EN-FAQ)

---

### ¿Qué es K8Dash?

Un dashboard web ligero para observar y operar clusters de Kubernetes desde el navegador. Es una
alternativa mejorada al *Kubernetes Dashboard* oficial, empaquetada como un único binario /
imagen Docker minúscula.

### ¿Necesito instalar algo en el cluster?

No es obligatorio. Puedes ejecutarlo **fuera** del cluster (con [Docker](Instalacion-Docker) o
el [binario](Instalacion-Binario)) apuntando a tu kubeconfig, o **dentro** del cluster
([Kubernetes](Instalacion-Kubernetes)). Para ver métricas de uso conviene tener
`metrics-server`, pero es opcional.

### ¿Cuál es la forma más rápida de probarlo?

Con Docker en una sola línea; ver el [Inicio rápido](Inicio-rapido).

### ¿En qué sistemas operativos funciona?

El servidor puede ejecutarse en Linux, Windows o MacOS (imagen Docker multi-arch amd64/arm64 y binarios de Linux). La
**interfaz web** funciona en cualquier navegador moderno de escritorio o móvil, y puede
**instalarse como PWA** en Windows, macOS, Linux, Android e iOS.

### ¿Está en español?

Sí. La interfaz está disponible en **español e inglés**, con selector de idioma. Esta Wiki
también está publicada en **ambos idiomas**: usa el selector "🌐 Idioma" del principio de cada
página o la barra lateral para cambiar entre español e [inglés](EN-Home).

### ¿Es seguro? ¿Puedo exponerlo a Internet?

K8Dash hereda **exactamente** los permisos del kubeconfig/ServiceAccount con el que se ejecuta.
Incluye [autenticación opcional](Autenticacion) (usuario/contraseña u OIDC) con protección
contra fuerza bruta, protección **anti-CSRF**, **cabeceras de seguridad** (CSP,
anti-clickjacking, HSTS) y **CORS configurable** (ver [Seguridad](Seguridad)).
**No lo expongas a Internet sin activar la autenticación y servirlo tras
[HTTPS](Exposicion-Ingress).**

### ¿Tengo que cambiar algo al actualizar a la última versión?

**No.** Los valores por defecto de las nuevas opciones de seguridad reproducen el
comportamiento anterior allí donde hacerlo no supone un riesgo directo, así que tu
instalación seguirá funcionando igual. Aun así, si expones el dashboard, conviene revisar la
[lista de comprobación para producción](Despliegue-Produccion).

### ¿Se me va a cerrar la sesión cada 12 horas?

Solo si dejas de usar el dashboard. Las sesiones **se renuevan automáticamente** mientras
trabajas, así que en la práctica caducan tras 12h de **inactividad**. Puedes cambiarlo con
`K8DASH_SESSION_TTL` (incluido `0` para volver a sesiones que no caducan).

Con **login OIDC**, además, la sesión se **reconstruye en segundo plano** con el
`refresh_token` del proveedor, de modo que no vuelves a ver su pantalla de acceso.

### Con OIDC, pasadas unas horas me vuelve a salir "Continuar con el proveedor de identidad"

Tu IdP no está entregando un `refresh_token`. En la aplicación que has creado en el proveedor,
**habilita el grant type `Refresh Token`** además de `Code` (suele venir
desactivado por defecto, que es la causa más habitual).

El scope `offline_access` —necesario en Entra ID, WSO2, Okta y Auth0— lo añade K8Dash
**automáticamente** si el *discovery* del IdP lo declara: no tienes que configurarlo.

Los pasos exactos para cada proveedor están en [Autenticación](Autenticacion#-grant-types-que-hay-que-habilitar-en-el-idp).

### Mis scripts que llaman a la API, ¿seguirán funcionando con la protección anti-CSRF?

Sí. En el modo por defecto (`auto`), el token solo se exige a peticiones que provienen de un
**navegador**. Los clientes programáticos (`curl`, scripts, integraciones de CI) no se ven
afectados. Si activas `K8DASH_CSRF=on`, deberás enviar la cabecera `X-CSRF-Token`; hay un
ejemplo con `curl` en [Seguridad](Seguridad).

### ¿Cómo controlo qué puede hacer K8Dash en mi cluster?

Limitando el **RBAC** del kubeconfig o del `ClusterRole` del manifiesto de despliegue. Si quitas
los verbos de escritura (`create`/`update`/`delete`), K8Dash pasa a ser de solo lectura para
esos recursos.

### ¿Puedo ver los logs y abrir una terminal en los pods?

Sí: [logs en tiempo real](Acciones-interactivas) (por pod o agregados de un workload) y
**terminal interactivo** (`kubectl exec`) contra el contenedor de cada pod.

### ¿Puedo editar recursos, no solo verlos?

Sí. Puedes escalar, reiniciar, eliminar, editar Secrets y **editar el manifiesto YAML** de casi
cualquier recurso (incluidos CRDs), siempre que tus permisos RBAC lo permitan. Ver
[Acciones interactivas](Acciones-interactivas).

### ¿Soporta Helm?

Sí, releases de **Helm v3**: listar, inspeccionar (valores, manifiesto, notas, historial,
recursos), hacer **rollback** y **desinstalar**.

### ¿Cómo cambio el puerto por defecto?

Con la variable `K8DASH_ADDR` (por defecto `:8080`). Ver [Configuración](Configuracion).

### ¿Cómo actualizo a una versión nueva?

- **Docker:** vuelve a hacer `docker pull` del tag deseado y reinicia el contenedor.
- **Kubernetes:** `kubectl -n k8dash rollout restart deployment/k8dash` (si usas `latest`) o
  `set image` a un tag concreto.
- **Binario:** descarga el nuevo binario desde las releases y sustitúyelo.

La sección **"Información"** del dashboard te avisa cuando hay una versión más reciente.

### ¿Puedo fijar una versión concreta?

Sí. Además de `latest`, cada release publica su tag semántico (`vX.Y.Z`). En producción es
recomendable **fijar la versión**.

### ¿Cómo verifico que el binario descargado es auténtico?

Comparando su **checksum SHA-256** con el fichero `SHA256SUMS.txt` de la release. Ver
[Verificar la integridad del binario](Verificar-Integridad).

### He activado el login y me he quedado fuera. ¿Qué hago?

Arranca con `K8DASH_AUTH_DISABLED=1` para recuperar el acceso sin login y reconfigurarlo. Ver
[Configuración](Configuracion).

### ¿Qué licencia tiene?

Creative Commons Attribution-NonCommercial-ShareAlike (**CC BY-NC-SA**).

### ¿Dónde reporto un problema o sugerencia?

En el [repositorio del proyecto](https://github.com/FerMdez/K8Dash/issues).
