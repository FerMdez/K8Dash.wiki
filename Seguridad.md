# 🛡️ Seguridad (CORS, cabeceras, CSRF y sesiones)

**🌐 Idioma:** Español · [English](EN-Security)

Esta página reúne todas las opciones de **endurecimiento** del servidor de K8Dash. Todas se
configuran con **variables de entorno** al arrancar, igual que el resto de ajustes (ver
[Configuración](Configuracion)).

> ✅ **Compatibilidad:** los valores por defecto reproducen el comportamiento de versiones
> anteriores allí donde hacerlo no supone un riesgo directo. Una instalación existente
> **sigue funcionando igual tras actualizar**, sin tocar nada.

> ⚠️ Recuerda que K8Dash hereda los permisos del ServiceAccount con el que corre. Estas
> opciones protegen el **acceso al dashboard**; el alcance de lo que puede hacer quien entre
> lo define el **RBAC** (ver [Instalación en Kubernetes](Instalacion-Kubernetes)).

---

## Resumen rápido

| Quiero... | Variable |
|-----------|----------|
| Limitar qué webs pueden llamar a la API | `K8DASH_CORS_ORIGINS` |
| Permitir que el dashboard se muestre en un iframe | `K8DASH_FRAME_OPTIONS` |
| Ajustar o desactivar la CSP | `K8DASH_CSP` |
| Indicar cuál es mi proxy/Ingress | `K8DASH_TRUSTED_PROXIES` |
| Endurecer o relajar la protección anti-CSRF | `K8DASH_CSRF` |
| Cambiar cuánto dura una sesión | `K8DASH_SESSION_TTL` |
| Blindar la configuración inicial del login | `K8DASH_SETUP_TOKEN` |

**Configuración recomendada en producción:**

```bash
K8DASH_CORS_ORIGINS="https://dashboard.example.com"
K8DASH_TRUSTED_PROXIES="10.42.0.0/16"    # la red de tu Ingress
K8DASH_CSRF=on
K8DASH_SESSION_TTL=8h
K8DASH_SETUP_TOKEN="<token largo y aleatorio>"
```

> 🚀 ¿Vas a poner K8Dash en producción? Sigue la guía completa
> **[Despliegue en producción](Despliegue-Produccion)**: reúne en una sola lista de
> comprobación estas variables junto con el resto de recomendaciones (HTTPS, RBAC,
> `NetworkPolicy`, versionado…).

---

## 🌐 CORS

**CORS** (*Cross-Origin Resource Sharing*) controla qué páginas web alojadas en **otros
dominios** pueden leer las respuestas de la API de K8Dash desde el navegador de un usuario.

Por defecto se permite **cualquier origen** (`*`), que es cómodo en desarrollo pero laxo en
producción: si alguien de tu organización visita una web maliciosa mientras tiene sesión
abierta, esa web podría leer datos del cluster.

### Variables

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_CORS_ORIGINS` | `*` | Orígenes permitidos (`Access-Control-Allow-Origin`). `*` o lista separada por comas. |
| `K8DASH_CORS_METHODS` | `GET, POST, PUT, DELETE, OPTIONS` | Métodos permitidos (`Access-Control-Allow-Methods`). |
| `K8DASH_CORS_HEADERS` | `Content-Type, Authorization` | Cabeceras permitidas (`Access-Control-Allow-Headers`). |
| `K8DASH_CORS_CREDENTIALS` | `false` | Añade `Access-Control-Allow-Credentials: true`. Requiere lista explícita de orígenes. |
| `K8DASH_CORS_MAX_AGE` | *(sin definir)* | Segundos de caché del *preflight* (`Access-Control-Max-Age`). |

### Ejemplos

```bash
# Un solo dominio (lo habitual)
export K8DASH_CORS_ORIGINS="https://dashboard.example.com"

# Varios dominios
export K8DASH_CORS_ORIGINS="https://dashboard.example.com, https://admin.example.com"

# Métodos y cabeceras a medida
export K8DASH_CORS_METHODS="GET, POST, OPTIONS"
export K8DASH_CORS_HEADERS="Content-Type, Authorization, X-CSRF-Token"
```

### Cómo se comporta

- Con `*`: se responde `Access-Control-Allow-Origin: *` (comportamiento clásico).
- Con una **lista**: se devuelve el origen exacto y se añade `Vary: Origin` para no
  envenenar cachés intermedias. A los orígenes **no listados no se les envía ninguna
  cabecera CORS**, con lo que el navegador bloquea la lectura de la respuesta.

> 💡 **El dashboard no se ve afectado.** El SPA se sirve desde el mismo origen que la API,
> así que restringir CORS solo limita a **terceros**. Si tras cambiarlo el dashboard deja de
> funcionar, revisa que estés accediendo por el dominio que has indicado.

---

## 🛡️ Cabeceras de seguridad

K8Dash añade cabeceras estándar a todas sus respuestas para reducir la superficie de ataque
en el navegador.

| Cabecera | Variable | Por defecto | Protege frente a |
|----------|----------|-------------|------------------|
| `Content-Security-Policy` | `K8DASH_CSP` | política estricta `self` | XSS y carga de recursos externos |
| `X-Frame-Options` | `K8DASH_FRAME_OPTIONS` | `DENY` | *clickjacking* |
| `X-Content-Type-Options` | *(fijo)* | `nosniff` | *MIME sniffing* |
| `Referrer-Policy` | `K8DASH_REFERRER_POLICY` | `same-origin` | fuga de URLs internas |
| `Permissions-Policy` | `K8DASH_PERMISSIONS_POLICY` | cámara/micro/geo off | acceso indebido a APIs del navegador |
| `Strict-Transport-Security` | `K8DASH_HSTS` | `max-age=31536000; includeSubDomains` | *downgrade* a HTTP |

### Notas importantes

- **HSTS solo se envía sobre HTTPS.** Un despliegue local sin TLS nunca lo recibe, así que
  no puede dejarte fuera por accidente.
- El **proxy de port-forward** (`/api/portforward/{id}/proxy/...`) queda **excluido** de
  estas cabeceras: sirve aplicaciones de terceros a las que nuestra CSP rompería.
- Cualquier cabecera puede desactivarse con el valor `off`.

### Ejemplos

```bash
# Permitir incrustar el dashboard en tu portal interno
export K8DASH_FRAME_OPTIONS="SAMEORIGIN"
export K8DASH_CSP="default-src 'self'; frame-ancestors 'self'"

# Desactivar la CSP por completo (no recomendado)
export K8DASH_CSP=off

# HSTS más agresivo, con precarga
export K8DASH_HSTS="max-age=63072000; includeSubDomains; preload"
```

---

## 🔀 Proxies de confianza

Las cabeceras `X-Forwarded-For`, `X-Forwarded-Proto` y `X-Forwarded-Host` las puede
**escribir cualquier cliente**: solo son fiables si las añade un proxy tuyo.

K8Dash las usa para tres cosas:

1. Identificar la IP del cliente en el **control de fuerza bruta** del login.
2. Decidir si la conexión es HTTPS y marcar la **cookie de sesión** como `Secure`.
3. Deducir la **Redirect URL** de OIDC cuando no está configurada.

Por eso solo se aceptan cuando la petición llega desde una red declarada como de confianza.

| Valor | Significado |
|-------|-------------|
| *(sin definir)* | **Por defecto:** loopback + redes privadas (RFC1918, link-local, IPv6 ULA, CGNAT). Cubre el caso normal de Kubernetes/Docker. |
| `10.0.0.0/8, 192.168.1.10` | Lista de CIDR y/o IPs concretas. |
| `none` | No confiar en ninguna cabecera (usar siempre la IP del socket). |
| `all` | Confiar en cualquiera (**comportamiento de versiones anteriores**). |

```bash
# Solo tu Ingress (lo más seguro si conoces su red)
export K8DASH_TRUSTED_PROXIES="10.42.0.0/16"

# K8Dash expuesto directamente, sin proxy delante
export K8DASH_TRUSTED_PROXIES="none"
```

### Cómo se resuelve la IP real

Cuando hay varios saltos, la cadena de `X-Forwarded-For` se recorre **de derecha a
izquierda** descartando las direcciones que son proxies conocidos. El primer nodo **no**
confiable es el cliente real, de modo que las entradas que el atacante haya inyectado al
principio de la lista se ignoran.

> ⚠️ Si defines `none` pero **sí** tienes un proxy delante, todos los intentos de login
> parecerán venir de la IP del proxy y el bloqueo por fuerza bruta afectará a todos los
> usuarios a la vez. Declara correctamente tu red.

---

## 🔑 Protección anti-CSRF

Un ataque **CSRF** consigue que tu navegador ejecute acciones en el dashboard sin que te des
cuenta, aprovechando que ya tienes la sesión iniciada (por ejemplo, borrar un Deployment al
visitar una web maliciosa).

K8Dash protege todas las operaciones que **modifican** estado (`POST`, `PUT`, `PATCH`,
`DELETE`) con un token:

1. El servidor emite la cookie `k8dash_csrf` con un token firmado (legible por JavaScript).
2. El frontend reenvía ese valor en la cabecera `X-CSRF-Token` en cada mutación.
3. El servidor comprueba que cabecera y cookie coinciden y que la firma es válida.

Una web de terceros puede hacer que el navegador **envíe** la cookie, pero **no puede
leerla** (política del mismo origen), así que no puede construir la cabecera.

### Modos

| Valor de `K8DASH_CSRF` | Comportamiento |
|------------------------|----------------|
| `auto` *(por defecto)* | Se exige solo a peticiones de **navegador** (las que incluyen `Origin`, `Referer` o `Sec-Fetch-Site`). **Los scripts, `curl` e integraciones de CI siguen funcionando sin cambios.** |
| `on` | Se exige **siempre**, también a clientes programáticos. |
| `off` | Desactivado (comportamiento previo). |

```bash
export K8DASH_CSRF=on
```

### Usar la API con el modo `on`

Obtén el token de la cookie `k8dash_csrf` (o del campo `csrf` de `GET /api/auth/config`) y
envíalo en la cabecera:

```bash
# 1. Login guardando las cookies
curl -c cookies.txt -X POST https://dashboard.example.com/api/auth/login \
  -H 'Content-Type: application/json' \
  -d '{"username":"admin","password":"tu-clave"}'

# 2. Extraer el token de la cookie
TOKEN=$(grep k8dash_csrf cookies.txt | awk '{print $7}')

# 3. Usarlo en las mutaciones
curl -b cookies.txt -X DELETE \
  -H "X-CSRF-Token: $TOKEN" \
  https://dashboard.example.com/api/pods/default/mi-pod
```

> El proxy de port-forward está exento de esta comprobación: las aplicaciones reenviadas no
> conocen nuestro token.

---

## ⏱️ Duración y revocación de sesiones

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_SESSION_TTL` | `12h` | Tiempo de vida de la sesión. Acepta formato Go (`8h`, `30m`) o segundos (`3600`). `0` = **sin expiración** (comportamiento anterior). |

### Renovación automática

La sesión **se renueva sola** mientras usas el dashboard: cuando ha consumido más de la
mitad de su vida, la siguiente petición reemite la cookie con fecha nueva. En la práctica
esto significa que **solo se cierra tras 12h de inactividad**, no cada 12h de uso.

```bash
# Sesiones más cortas
export K8DASH_SESSION_TTL=2h

# Mantener el comportamiento anterior (sesiones que no caducan)
export K8DASH_SESSION_TTL=0
```

### Cerrar todas las sesiones

En **Configuración → Seguridad y acceso** encontrarás el botón **Cerrar todas las
sesiones**. Invalida de golpe todas las sesiones abiertas en cualquier navegador,
dispositivo y réplica del dashboard. **Tu sesión actual se conserva.**

Úsalo si sospechas que una cookie ha sido robada o si alguien ha dejado la sesión abierta en
un equipo compartido.

> Técnicamente incrementa un contador de "generación" persistido junto a la configuración,
> por lo que todas las cookies emitidas antes dejan de validar. También está disponible en
> la API: `POST /api/auth/sessions/revoke`.

---

## 🔐 Protección de la configuración de acceso

### Se exige siempre sesión

Con la autenticación **activa**, modificar la configuración de acceso
(`PUT /api/auth/config`) requiere **siempre** una sesión válida.

### Contraseña actual para cambios sensibles

Además, en el método **usuario y contraseña** se pide la **contraseña actual** para:

- cambiar la contraseña,
- cambiar el nombre de usuario,
- **desactivar** la autenticación,
- migrar a **OIDC**.

Así, aunque alguien te robe la cookie de sesión, no puede cambiar tus credenciales ni
dejarte fuera de tu propio dashboard. El campo aparece automáticamente en
**Configuración → Seguridad y acceso**.

### 🔑 Verificación en dos pasos (2FA)

En el método **usuario y contraseña** puedes activar un **segundo factor (2FA)** opcional:
además de la contraseña, al iniciar sesión se pide un código temporal de una app de
autenticación (**Google Authenticator**, **Microsoft Authenticator**, Authy, etc.). Así, una
contraseña filtrada **no basta** para entrar. Al activarlo se generan **códigos de respaldo**
(de un solo uso, mostrados una única vez) para recuperar el acceso si pierdes el móvil, y puedes
**recordar el dispositivo** para no volver a pedir el código en ese navegador durante 30 días.
Es la protección recomendada para cuentas con acceso administrativo.

> Pasos detallados en [Autenticación → Verificación en dos pasos (2FA)](Autenticacion#-verificación-en-dos-pasos-2fa).

### Token de configuración inicial

Cuando la autenticación **aún no está configurada**, cualquiera con acceso de red podría
activarla con sus propias credenciales y quedarse con el dashboard. Para blindar esa ventana
inicial, define:

```bash
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

Con esta variable definida, el formulario de **Seguridad y acceso** pedirá el token antes de
permitir configurar la autenticación por primera vez. Puedes retirarla una vez el login esté
activo.

> 💡 Si no defines esta variable, la configuración inicial funciona exactamente igual que en
> versiones anteriores.

---

## 🪪 Seguridad del flujo OIDC

Además de validar `issuer`, `audience`, `nonce` y expiración, K8Dash ahora:

- **Verifica criptográficamente la firma del `id_token`** contra el **JWKS** publicado por
  tu proveedor (`jwks_uri` del *discovery*). Soporta RS256/384/512, PS256/384/512 y
  ES256/384/512, y rechaza los tokens con `alg: none`. El JWKS se cachea y se refresca solo
  cuando el IdP rota sus claves.
- **Comprueba que el `issuer` publicado** en el documento de *discovery* coincide con el
  configurado.
- **Exige `https://`** en la Issuer URL. Se permite `http://` únicamente hacia `localhost`
  (desarrollo).

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_OIDC_ALLOW_INSECURE_ISSUER` | `false` | Permite un *issuer* `http://` remoto. Solo para IdP internos en redes aisladas. |
| `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY` | `false` | Desactiva la verificación de la firma. Válvula de escape para proveedores sin JWKS utilizable. |

> ⚠️ Ambas variables **reducen la seguridad**. Úsalas solo si tu proveedor lo obliga y
> entiendes las implicaciones.

### Renovación de la sesión en segundo plano

Para que el usuario no se reencuentre con la pantalla del proveedor cada vez que caduca la
sesión, K8Dash guarda el `refresh_token` del IdP y lo canjea por detrás cuando hace falta.

| Aspecto | Cómo está protegido |
|---------|---------------------|
| **Almacenamiento** | Cookie `k8dash_oidc_rt` **cifrada y autenticada con AES-256-GCM**. La clave se deriva del secreto de sesión persistido en el Secret `k8dash-auth`, con separación de dominio respecto a la clave de firma de las cookies. |
| **Acceso desde el navegador** | La cookie es **`HttpOnly`**: ningún JavaScript (ni un XSS) puede leerla. También es `SameSite=Lax` y `Secure` bajo HTTPS. |
| **Manipulación** | AES-GCM autentica el contenido: cualquier alteración de un solo byte invalida la cookie. |
| **Reutilización cruzada** | El token queda **atado al issuer y al Client ID** con los que se obtuvo: si cambias de proveedor o de cliente, se descarta en lugar de enviarse a otro IdP. |
| **Revalidación** | En **cada renovación** se vuelve a verificar la firma del `id_token`, el `issuer`, la audiencia, la expiración y las **listas blancas** de emails/grupos. Una cuenta deshabilitada o expulsada de un grupo pierde el acceso instantáneamente. |
| **Revocación** | *Cerrar todas las sesiones* invalida los `refresh_token` (van anclados al *epoch* de sesiones) **y marca los navegadores afectados para exigirles un inicio de sesión explícito**, de modo que el SSO silencioso no pueda readmitirlos. El *logout* hace lo mismo con el navegador actual. |
| **Vida máxima** | `K8DASH_OIDC_REFRESH_TTL` (7 días por defecto) limita cuánto tiempo se acepta, con independencia de lo que diga el IdP. |
| **Abuso del IdP** | Las renovaciones concurrentes se **serializan** y los fallos se recuerdan con *backoff*, evitando ráfagas de peticiones al proveedor. |

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_OIDC_REFRESH` | `true` | Renovación en segundo plano con el `refresh_token`. `0` la desactiva (se vuelve al comportamiento anterior). |
| `K8DASH_OIDC_REFRESH_TTL` | `168h` | Vida máxima local del `refresh_token`. `0` = sin límite propio (manda el IdP). |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Reintento SSO silencioso (`prompt=none`) antes de mostrar la pantalla de acceso. |

> 🔒 **Endurecimiento recomendado:** combina un `K8DASH_SESSION_TTL` **corto** (4-8 h) con un
> `K8DASH_OIDC_REFRESH_TTL` mayor. Así la cookie de sesión, que viaja en cada petición, 
> tiene una ventana de uso reducida, mientras que la comodidad la aporta el `refresh_token`,
> que **revalida la identidad contra el IdP** en cada uso.
>
> En entornos de máxima criticidad puedes desactivar ambos mecanismos
> (`K8DASH_OIDC_REFRESH=0` y `K8DASH_OIDC_SILENT_LOGIN=0`) para forzar una autenticación
> explícita en el IdP cada vez que caduque la sesión.

Ver también: [Autenticación](Autenticacion).

---

## 🚫 Protección contra fuerza bruta

El login está protegido en **dos niveles**:

| Nivel | Umbral | Bloqueo |
|-------|--------|---------|
| **Por IP** | 5 intentos fallidos | 5 min, duplicándose en cada fallo posterior (hasta 24h) |
| **Global por cuenta** | 15 fallos contra el mismo usuario desde **cualquier** origen | 5 min, duplicándose (hasta 1 h) |

El segundo nivel cierra el vector de repartir el ataque entre muchas direcciones IP. Un
login correcto **reinicia ambos contadores**.

La pantalla de acceso muestra una cuenta atrás y deshabilita el formulario mientras dura el
bloqueo (respuesta HTTP `429` con cabecera `Retry-After`).

> Si te bloqueas a ti mismo, puedes recuperar el acceso arrancando con
> `K8DASH_AUTH_DISABLED=1` (ver [Configuración](Configuracion)).

---

## ✅ Lista de comprobación para producción

> 🚀 Esta lista cubre los puntos de **seguridad del servidor**. La versión ampliada, que
> incluye además exposición, RBAC, versionado y verificación posterior, está en
> **[Despliegue en producción](Despliegue-Produccion)**.

- [ ] **Autenticación activada** ([Autenticación](Autenticacion)).
- [ ] Dashboard servido **tras HTTPS** ([Exposición con Ingress y TLS](Exposicion-Ingress)).
- [ ] `K8DASH_CORS_ORIGINS` restringido a tu dominio.
- [ ] `K8DASH_TRUSTED_PROXIES` apuntando a la red de tu Ingress.
- [ ] `K8DASH_CSRF=on`.
- [ ] `K8DASH_SESSION_TTL` acorde a tu política interna.
- [ ] `K8DASH_SETUP_TOKEN` definido durante el despliegue inicial.
- [ ] **RBAC** del ServiceAccount limitado a lo necesario.
- [ ] `NetworkPolicy` que restrinja quién puede alcanzar el pod.
- [ ] Contraseña **larga** (mucho más que el mínimo de 6 caracteres) o, mejor, OIDC con
      listas blancas de emails/grupos.

---

## Comprobar la configuración aplicada

Al arrancar, K8Dash resume su política de seguridad en el log:

```
[k8dash] seguridad: CORS origins=https://dashboard.example.com
[k8dash] seguridad: proxies de confianza=1 redes
[k8dash] seguridad: protección anti-CSRF estricta (todas las mutaciones)
[k8dash] seguridad: duración de sesión=8h0m0s (con renovación automática)
[k8dash] seguridad: token de configuración inicial ACTIVO (K8DASH_SETUP_TOKEN)
```

```bash
kubectl -n k8dash logs deploy/k8dash | grep seguridad
```

También puedes verificar las cabeceras desde fuera:

```bash
curl -I https://dashboard.example.com/
```

---

## Siguiente paso

- Lista de comprobación integral: [🚀 Despliegue en producción](Despliegue-Produccion).
- Configurar el login: [Autenticación](Autenticacion).
- Resto de variables de arranque: [Configuración](Configuracion).
- Publicar el dashboard con TLS: [Exposición con Ingress y TLS](Exposicion-Ingress).
