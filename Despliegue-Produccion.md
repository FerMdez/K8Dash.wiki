# 🚀 Despliegue en producción

**🌐 Idioma:** Español · [English](EN-Production-Deployment)

Esta página **resume en un solo sitio** todas las recomendaciones que aparecen repartidas por
el resto de la Wiki, ordenadas como una **lista de comprobación** que puedes seguir de arriba
abajo antes de poner K8Dash a disposición de tu equipo o de Internet.

> 💡 **No sustituye a las demás páginas:** cada punto enlaza con la sección donde se explica
> en detalle. Úsala como guion de despliegue y como *checklist* de revisión periódica.

> ⚠️ **La regla de oro:** K8Dash hereda **exactamente** los permisos del `kubeconfig` o
> `ServiceAccount` con el que se ejecuta. Quien entre en el dashboard puede hacer todo lo que
> permita ese RBAC. Proteger el acceso **y** limitar los permisos son dos medidas
> complementarias: necesitas las dos.

---

## 📋 Lista de comprobación rápida

Copia esta lista y ve marcando cada punto. El detalle de cada uno está más abajo.

### 🔐 Acceso y autenticación

- [ ] **Autenticación activada** antes de exponer nada → [Autenticación](Autenticacion)
- [ ] Contraseña **larga y aleatoria** (muy por encima del mínimo de 6 caracteres) o, mejor,
      **OIDC** con listas blancas de emails/grupos → [Autenticación](Autenticacion)
- [ ] `K8DASH_SETUP_TOKEN` definido **durante el despliegue inicial** → [Seguridad](Seguridad)
- [ ] `K8DASH_SESSION_TTL` acorde a tu política interna (p. ej. `8h`) → [Seguridad](Seguridad)
- [ ] `K8DASH_AUTH_DISABLED` **sin definir** (o a `false`) en producción → [Configuración](Configuracion)

**Si usas OIDC:**

- [ ] Grant types **`Code` + `Refresh Token`** habilitados en el IdP (los demás **desactivados**) → [Autenticación](Autenticacion)
- [ ] `K8DASH_OIDC_REFRESH_TTL` acorde a tu política de acceso (p. ej. `72h`) → [Seguridad](Seguridad)
- [ ] Vida del `refresh_token` en el **IdP** revisada (suele ser 24h por defecto) → [Autenticación](Autenticacion)
- [ ] Decidido si mantienes el **SSO silencioso** (`K8DASH_OIDC_SILENT_LOGIN`) en equipos compartidos → [Seguridad](Seguridad)

### 🌐 Exposición y red

- [ ] Dashboard servido **siempre tras HTTPS** → [Exposición con Ingress y TLS](Exposicion-Ingress)
- [ ] El Ingress reenvía `X-Forwarded-Proto: https` al backend → [Exposición con Ingress y TLS](Exposicion-Ingress)
- [ ] Timeouts amplios y **soporte de WebSocket** en el Ingress → [Exposición con Ingress y TLS](Exposicion-Ingress)
- [ ] `K8DASH_TRUSTED_PROXIES` apuntando a la **red real de tu Ingress** → [Seguridad](Seguridad)
- [ ] `K8DASH_CORS_ORIGINS` restringido a **tu dominio** → [Seguridad](Seguridad)
- [ ] `NetworkPolicy` que restrinja quién puede alcanzar el pod → [Despliegue en Kubernetes](Instalacion-Kubernetes)

### 🛡️ Endurecimiento del servidor

- [ ] `K8DASH_CSRF=on` (protección anti-CSRF estricta) → [Seguridad](Seguridad)
- [ ] Cabeceras de seguridad **en sus valores por defecto** (CSP, HSTS, `X-Frame-Options`…) → [Seguridad](Seguridad)
- [ ] `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` y `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` **desactivadas** → [Seguridad](Seguridad)

### ☸️ Cluster y permisos

- [ ] **RBAC** del `ServiceAccount` limitado a lo que realmente necesitas → [Despliegue en Kubernetes](Instalacion-Kubernetes)
- [ ] Verbos de escritura (`create`/`update`/`patch`/`delete`) revisados en el `ClusterRole` → [Despliegue en Kubernetes](Instalacion-Kubernetes)
- [ ] `Deployment` endurecido: rootless, FS de solo lectura, sin capabilities *(ya en el manifiesto)* → [Despliegue en Kubernetes](Instalacion-Kubernetes)
- [ ] *(Opcional)* [`metrics-server`](Requisitos-previos) instalado para ver CPU/memoria reales

### 📦 Versionado y suministro

- [ ] **Versión fijada** con un tag semántico en lugar de `latest` → [Instalación con Docker](Instalacion-Docker)
- [ ] Binario descargado **verificado con SHA-256** (si no usas contenedores) → [Verificar la integridad](Verificar-Integridad)

### ✅ Verificación posterior

- [ ] Log de arranque revisado (`grep seguridad`) → [ver más abajo](#-verificar-lo-aplicado)
- [ ] Cabeceras comprobadas desde fuera con `curl -I` → [ver más abajo](#-verificar-lo-aplicado)
- [ ] Login probado desde un navegador **limpio** (ventana privada)
- [ ] Logs en tiempo real y terminal probados (validan los **WebSockets** del Ingress)

---

## 1. 🔐 Acceso y autenticación

**Activa la autenticación antes que nada.** Mientras el login no está configurado, cualquiera
con acceso de red podría activarlo con **sus propias** credenciales y quedarse con el
dashboard.

| Recomendación | Por qué |
|---------------|---------|
| **Activar el login** ([Autenticación](Autenticacion)) | Sin él, cualquiera que alcance el puerto controla el cluster con los permisos del ServiceAccount. |
| **Definir `K8DASH_SETUP_TOKEN`** | Blinda la ventana inicial en la que el dashboard todavía no tiene login. Puedes retirarla una vez configurado. |
| **Preferir OIDC** frente a usuario/contraseña | Centraliza el ciclo de vida de las cuentas (altas/bajas) y permite **listas blancas** por email o grupo. |
| **Contraseña larga** si usas el método local | El mínimo de 6 caracteres es solo un mínimo técnico, no una recomendación. |
| **`K8DASH_SESSION_TTL` ajustado** | Las sesiones se renuevan solas mientras se usa el dashboard, así que un valor como `8h` significa "8 h de **inactividad**", no de uso. |
| **No dejar `K8DASH_AUTH_DISABLED` activa** | Es una **válvula de emergencia** para recuperar el acceso: si se queda puesta, el dashboard queda abierto. |

```bash
# Genera el token de configuración inicial
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
export K8DASH_SESSION_TTL=8h
```

> 🧯 **Plan de recuperación:** si te bloqueas (contraseña olvidada, IdP caído o bloqueo por
> fuerza bruta), arranca con `K8DASH_AUTH_DISABLED=1`, reconfigura el acceso y **vuelve a
> quitarla**. Ver [Configuración](Configuracion).

### Si usas OIDC: sesión, renovación y grant types

Con un IdP externo hay **dos relojes** en juego, y conviene entender cómo se combinan:

| Reloj | Variable | Qué controla |
|-------|----------|--------------|
| **Sesión del dashboard** | `K8DASH_SESSION_TTL` (`12h`) | Vida de la cookie que viaja en **cada petición**. Es la ventana de riesgo si esa cookie fuera robada. |
| **Renovación con el IdP** | `K8DASH_OIDC_REFRESH_TTL` (`168h`) | Cuánto puede estar el usuario **sin entrar** antes de tener que volver a autenticarse en el proveedor. |

| Recomendación | Por qué |
|---------------|---------|
| **Habilitar `Refresh Token` en el IdP** (además de `Code`) | Sin ese grant, la sesión **no puede renovarse** y a los usuarios les reaparece la pantalla del proveedor al caducar. |
| **Desactivar el resto de grant types** en el IdP | K8Dash solo usa `authorization_code` y `refresh_token`. Implicit, Password y Client Credentials amplían la superficie de ataque sin aportar nada. |
| **`K8DASH_SESSION_TTL` corto + `K8DASH_OIDC_REFRESH_TTL` largo** | Reduce la ventana de uso de una cookie robada **sin** penalizar la comodidad: la renovación **revalida la identidad contra el IdP** (firma, listas blancas), así que una cuenta deshabilitada pierde el acceso enseguida. |
| **Revisar la vida del `refresh_token` en el IdP** | El proveedor manda: si su valor es menor que `K8DASH_OIDC_REFRESH_TTL`, será el que aplique (la mayoría de proveedores de identidad usa 24h por defecto; Keycloak depende de la *SSO Session Idle*). |
| **Valorar `K8DASH_OIDC_SILENT_LOGIN`** | El acceso SSO silencioso es cómodo, pero en **equipos compartidos** puede reentrar automáticamente si queda una sesión abierta en el IdP. Ponlo a `0` si tu entorno lo requiere (el *logout* explícito ya lo desactiva). |
| **Desactivarlo todo en entornos críticos** | `K8DASH_OIDC_REFRESH=0` y `K8DASH_OIDC_SILENT_LOGIN=0` fuerzan una **autenticación explícita** en el IdP cada vez que caduque la sesión. |

```bash
# Equilibrio recomendado: cookie de vida corta, renovación de varios días
export K8DASH_SESSION_TTL=8h
export K8DASH_OIDC_REFRESH_TTL=72h
```

> 🔐 El `refresh_token` se guarda en la cookie `k8dash_oidc_rt`, **cifrada con AES-256-GCM** y
> marcada `HttpOnly` (ilegible desde JavaScript). Queda **atado al issuer y al Client ID** con
> los que se obtuvo, y *Cerrar todas las sesiones* también lo invalida. Detalle del modelo de
> seguridad en [Seguridad](Seguridad).

**Protección contra fuerza bruta** (automática, no hay que configurar nada): 5 fallos por IP
bloquean 5 min duplicándose hasta 24h, y 15 fallos contra la misma cuenta desde cualquier
origen la bloquean hasta 1 h. Para que el bloqueo por IP identifique bien al cliente,
**declara tu proxy** (siguiente punto). Detalle en [Seguridad](Seguridad).

👉 Detalle completo: [Autenticación](Autenticacion) · [Seguridad](Seguridad)

---

## 2. 🌐 Exposición: HTTPS, Ingress y proxies

**HTTPS no es opcional en producción:** la cookie de sesión solo se marca `Secure` cuando la
petición llega por HTTPS (directamente o a través de un **proxy de confianza** que fije
`X-Forwarded-Proto: https`).

| Recomendación | Por qué |
|---------------|---------|
| **TLS en el Ingress** (idealmente con [cert-manager](https://cert-manager.io/)) | Cookie `Secure`, HSTS efectivo y tráfico cifrado. |
| **Reenviar `X-Forwarded-Proto: https`** | Sin ella, K8Dash cree que la conexión es HTTP y no marca la cookie como `Secure`. |
| **Timeouts amplios + WebSocket** en el Ingress | Los logs en directo, los eventos y el terminal usan `/api/ws/...`. Sin *Upgrade* verás *"WebSocket connection failed"*. |
| **`K8DASH_TRUSTED_PROXIES` con tu red real** | Las cabeceras `X-Forwarded-*` las puede falsificar cualquiera; solo se aceptan desde redes declaradas. |
| **`K8DASH_CORS_ORIGINS` con tu dominio** | Evita que una web de terceros lea respuestas de la API desde el navegador de tus usuarios. |
| **`NetworkPolicy`** delante del pod | Reduce quién puede siquiera intentar alcanzar el dashboard. |

```bash
K8DASH_CORS_ORIGINS="https://dashboard.example.com"
K8DASH_TRUSTED_PROXIES="10.42.0.0/16"   # la red de tu Ingress, no "all"
```

> ⚠️ **Evita `K8DASH_TRUSTED_PROXIES=all`** en producción: permitiría a un atacante cambiar la
> IP declarada en cada intento y **saltarse el bloqueo por fuerza bruta**. Y evita también
> `none` si **sí** tienes un proxy delante: todos los intentos parecerían venir de la misma IP
> y el bloqueo afectaría a todos los usuarios a la vez.

> 💡 Restringir CORS **no afecta al dashboard**: el SPA se sirve desde el mismo origen que la
> API, así que la restricción solo limita a terceros.

👉 Detalle completo: [Exposición con Ingress y TLS](Exposicion-Ingress) · [Seguridad](Seguridad)

---

## 3. 🛡️ Endurecimiento del servidor

Las cabeceras de seguridad (CSP, `X-Frame-Options`, `X-Content-Type-Options`,
`Referrer-Policy`, `Permissions-Policy` y HSTS) vienen **activadas por defecto** con valores
seguros: en producción lo recomendable es **no tocarlas**.

| Variable | Valor recomendado | Nota |
|----------|-------------------|------|
| `K8DASH_CSRF` | `on` | Exige el token anti-CSRF **siempre**, también a clientes programáticos. Si automatizas la API, lee el token de la cookie `k8dash_csrf` y envíalo en `X-CSRF-Token`. |
| `K8DASH_CSP` | *(por defecto)* | Solo cámbiala si necesitas incrustar el dashboard en otra herramienta. |
| `K8DASH_FRAME_OPTIONS` | `DENY` *(por defecto)* | Usa `SAMEORIGIN` únicamente si lo embebes en tu portal interno. |
| `K8DASH_HSTS` | *(por defecto)* | Solo se emite bajo HTTPS, así que no puede dejarte fuera en un entorno sin TLS. |
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | *(sin definir)* | Permitiría un *issuer* OIDC sin TLS. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | *(sin definir)* | Desactivaría la verificación de la firma del `id_token`. |
| `K8DASH_OIDC_REFRESH` | *(por defecto: `true`)* | Renovación de la sesión en segundo plano. Déjala activa salvo que tu política exija reautenticación explícita. |
| `K8DASH_OIDC_REFRESH_TTL` | `72h` *(o tu política)* | Margen máximo **sin entrar**. Evita `0` (sin límite propio) en producción: delegarías por completo la caducidad en el IdP. |
| `K8DASH_OIDC_SILENT_LOGIN` | *(por defecto: `true`)* | Ponlo a `0` en equipos compartidos o si prefieres que el usuario confirme siempre el acceso. |

> ℹ️ El **proxy de port-forward** (`/api/portforward/{id}/proxy/...`) queda excluido de estas
> cabeceras y de la comprobación CSRF de forma intencionada: sirve aplicaciones de terceros a
> las que nuestra política rompería.

👉 Detalle completo: [Seguridad](Seguridad)

---

## 4. ☸️ Permisos del cluster (RBAC)

El manifiesto [`deploy/kubernetes.yaml`](Instalacion-Kubernetes) ya aplica el **principio de
mínimo privilegio** y despliega un contenedor endurecido (no root, FS de solo lectura, sin
capabilities). Aun así, **revisa el `ClusterRole` según tu caso**:

- Si **no** quieres permitir edición de Secrets ni de manifiestos, quita los verbos
  `create`/`update`/`patch` correspondientes.
- Si **no** quieres permitir borrados desde el dashboard, quita `delete`.
- Recuerda que la [autenticación integrada](Autenticacion) necesita `create`/`update` sobre
  `secrets` **en el propio namespace del dashboard** (para el Secret `k8dash-auth`).

> ⚠️ Funcionalidades como el **port-forward**, el **terminal exec** y las acciones de **Helm**
> (rollback / desinstalación) permiten interactuar directamente con las cargas de trabajo.
> Concédelas solo a operadores de confianza: se controlan mediante el RBAC del ServiceAccount.

👉 Detalle completo: [Despliegue en Kubernetes](Instalacion-Kubernetes) · [Acciones interactivas](Acciones-interactivas)

---

## 5. 📦 Versionado y verificación del artefacto

| Recomendación | Por qué |
|---------------|---------|
| **Fijar el tag semántico** (`fermdez96/k8dash:1.36.17`) en lugar de `latest` | Despliegues reproducibles y actualizaciones controladas. |
| **Verificar el SHA-256** del binario si no usas contenedores | Garantiza que el ejecutable no ha sido alterado ni se corrompió al descargar. |

```bash
# Kubernetes: fijar la versión del Deployment
kubectl -n k8dash set image deployment/k8dash k8dash=fermdez96/k8dash:1.36.17

# Docker: fijar la versión de la imagen
docker pull fermdez96/k8dash:1.36.17
```

👉 Detalle completo: [Instalación con Docker](Instalacion-Docker) · [Verificar la integridad](Verificar-Integridad)

---

## 6. 🎛️ Ajustes de la interfaz recomendados

Son preferencias por navegador ([Configuración del dashboard](Configuracion-Dashboard)), pero
en producción conviene:

- Mantener activado **Confirmar acciones destructivas**: pide confirmación antes de eliminar o
  reiniciar recursos.
- Activar las **notificaciones** de Pods/Deployments/Nodos si el dashboard va a usarse como
  panel de vigilancia.
- Activar el aviso de **Actualizaciones de K8Dash** para enterarte de nuevas versiones.

👉 Detalle completo: [Configuración del dashboard](Configuracion-Dashboard)

---

## 📄 Configuración de referencia

### Kubernetes (`env:` del `Deployment`)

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
  # --- Solo si usas login OIDC ---
  - name: K8DASH_OIDC_REFRESH_TTL
    value: "72h"               # margen máximo sin entrar antes de volver al IdP
  # - name: K8DASH_OIDC_SILENT_LOGIN
  #   value: "0"               # descoméntalo en equipos compartidos
  # El token de configuración inicial conviene guardarlo en un Secret:
  - name: K8DASH_SETUP_TOKEN
    valueFrom:
      secretKeyRef:
        name: k8dash-bootstrap
        key: setupToken
```

### Docker

```bash
docker run -d --name k8dash \
  --restart unless-stopped \
  -p 8080:8080 \
  -e K8DASH_CORS_ORIGINS="https://dashboard.example.com" \
  -e K8DASH_TRUSTED_PROXIES="172.18.0.0/16" \
  -e K8DASH_CSRF=on \
  -e K8DASH_SESSION_TTL=8h \
  -e K8DASH_OIDC_REFRESH_TTL=72h \
  fermdez96/k8dash:1.36.17
```

### Binario / systemd

```bash
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"
export K8DASH_TRUSTED_PROXIES="10.0.0.0/8"
export K8DASH_CSRF=on
export K8DASH_SESSION_TTL=8h
export K8DASH_OIDC_REFRESH_TTL=72h   # solo si usas OIDC
./k8dash
```

---

## 🔍 Verificar lo aplicado

Al arrancar, K8Dash **resume su política de seguridad efectiva** en el log:

```
[k8dash] seguridad: CORS origins=https://dashboard.example.com
[k8dash] seguridad: proxies de confianza=1 redes
[k8dash] seguridad: protección anti-CSRF estricta (todas las mutaciones)
[k8dash] seguridad: duración de sesión=8h0m0s (con renovación automática)
[k8dash] seguridad: token de configuración inicial ACTIVO (K8DASH_SETUP_TOKEN)
[k8dash] seguridad: renovación OIDC en segundo plano ACTIVA (vida del refresh_token=72h0m0s)
[k8dash] seguridad: reintento SSO silencioso OIDC (prompt=none) ACTIVO
```

> 🔎 **Con OIDC, revisa además el log tras el primer inicio de sesión.** Si aparece
> *"el proveedor no devolvió refresh_token"*, falta habilitar el grant **`Refresh Token`** en
> la aplicación de tu IdP y la sesión **no podrá renovarse sola**:
>
> ```bash
> kubectl -n k8dash logs deploy/k8dash | grep "auth/oidc"
> ```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```

Comprueba también las cabeceras **desde fuera**, tal y como las ve un navegador:

```bash
curl -I https://dashboard.example.com/
```

Deberías ver `strict-transport-security`, `content-security-policy`, `x-frame-options`,
`x-content-type-options: nosniff`, `referrer-policy` y `permissions-policy`.

### Pruebas funcionales finales

1. **Login** desde una ventana privada: debe pedir credenciales.
2. **Logs en directo** de un pod: valida que el Ingress propaga los WebSockets.
3. **Terminal interactivo**: valida los WebSockets y los timeouts largos.
4. **Cerrar todas las sesiones** desde *Configuración → Seguridad y acceso*: comprueba que
   otros navegadores quedan fuera y el tuyo se conserva.
5. *(Con OIDC)* **Renovación de sesión**: borra la cookie `k8dash_session` desde las
   herramientas del navegador y recarga. Debes **entrar directamente**, sin ver la pantalla del
   proveedor: eso confirma que el `refresh_token` está funcionando.
6. *(Con OIDC)* **Cerrar sesión**: tras pulsar *Cerrar sesión* debe aparecer la pantalla de
   acceso y **no** volver a entrar solo, aunque sigas autenticado en el IdP.
7. *(Con OIDC)* **Cerrar todas las sesiones**: desde un segundo navegador con sesión iniciada,
   ejecuta la acción en el primero. El segundo debe quedar en la pantalla de acceso y, al
   pulsar el botón del proveedor, **el IdP debe pedirle credenciales de nuevo** (no entrar
   directamente). Es la comprobación de que la revocación es efectiva.

---

## 🔁 Mantenimiento periódico

- **Revisar actualizaciones**: la sección *Información* del dashboard comprueba
  automáticamente si hay una versión más reciente y muestra el `CHANGELOG`.
- **Rotar credenciales**: cambia la contraseña local o rota el *client secret* de OIDC según
  tu política.
- **Cerrar todas las sesiones** si sospechas que una cookie ha sido robada o si alguien deja
  una sesión abierta en un equipo compartido. Invalida también los `refresh_token` de OIDC y
  **obliga a todos los navegadores a iniciar sesión manualmente** (el acceso silencioso queda
  bloqueado hasta que el usuario se autentique de forma explícita), así que expulsa de verdad.
- **Revisar bajas de personal**: con OIDC basta con deshabilitar la cuenta (o sacarla del grupo
  permitido) en el IdP; la identidad se **revalida en cada renovación**, por lo que el acceso
  se pierde sin tocar el dashboard.
- **Auditar el RBAC** cuando cambien las necesidades del equipo.
- **Repasar esta lista** tras cada actualización mayor de K8Dash.

---

## Siguiente paso

- Endurecer el servidor al detalle: [🛡️ Seguridad](Seguridad).
- Configurar el login: [🔒 Autenticación](Autenticacion).
- Publicar con dominio y TLS: [🌐 Exposición con Ingress y TLS](Exposicion-Ingress).
- ¿Algo no funciona? [🩺 Solución de problemas](Solucion-de-Problemas) · [❓ FAQ](FAQ).
