# 🔒 Autenticación (login opcional)

**🌐 Idioma:** Español · [English](EN-Authentication)

K8Dash incluye un sistema de **login opcional** que puedes activar y configurar la primera vez
que arranca, o en cualquier momento, desde **Configuración → Seguridad y acceso**. Si no lo
activas, la aplicación funciona sin login.

> ⚠️ **Recomendación:** si vas a exponer el dashboard más allá de tu equipo (o a Internet),
> activa **siempre** la autenticación y sírvelo tras [HTTPS](Exposicion-Ingress).

> 🚀 ¿Despliegue de producción? Sigue la lista de comprobación completa en
> **[Despliegue en producción](Despliegue-Produccion)**.

> ℹ️ La configuración de autenticación se **persiste en el servidor** (Secret de Kubernetes
> `k8dash-auth`), por lo que es **global** para todo el dashboard y sobrevive a reinicios del
> pod. Requiere permiso RBAC `create`/`update` sobre `secrets` en el namespace del dashboard
> (incluido en el manifiesto de [`deploy/kubernetes.yaml`](Instalacion-Kubernetes)).

---

## Métodos disponibles

En **Configuración → Seguridad y acceso**, el selector **Método de autenticación** ofrece tres
opciones:

| Método | Descripción |
|--------|-------------|
| **Desactivada** | Sin login. La aplicación funciona como siempre (acceso libre). |
| **Usuario y contraseña** | Credenciales gestionadas por el propio dashboard. |
| **Proveedor externo (OIDC)** | Delega el acceso en tu proveedor de identidad (IdP) vía OIDC + OAuth2. |

---

## Método 1 - Usuario y contraseña

Ideal para un uso sencillo sin depender de un IdP externo.

### Opciones

| Campo | Descripción |
|-------|-------------|
| **Usuario** | Nombre de usuario local (p. ej. `admin`). |
| **Contraseña** | Mínimo **6 caracteres**. Al editar una configuración ya existente, déjala **en blanco para no cambiarla**. |

La contraseña se almacena con un hash **PBKDF2-HMAC-SHA256** (210 000 iteraciones + salt
aleatorio). Nunca se guarda en claro.

### Pasos

1. Ve a **Configuración → Seguridad y acceso**.
2. En **Método de autenticación**, elige **Usuario y contraseña**.
3. Rellena **Usuario** y **Contraseña**.
4. Pulsa **Guardar configuración**. A partir de ese momento, cada navegador nuevo pedirá
   credenciales.

### Protección contra fuerza bruta

Actúa en **dos niveles** complementarios:

| Nivel | Umbral | Bloqueo |
|-------|--------|---------|
| **Por IP** | 5 intentos fallidos desde la misma dirección | 5 min, duplicándose en cada fallo posterior (hasta 24 h) |
| **Global por cuenta** | 15 fallos contra el mismo usuario desde **cualquier** origen | 5 min, duplicándose (hasta 1 h) |

- El nivel **global** cierra el vector de repartir el ataque entre muchas direcciones IP.
- Un login correcto **reinicia ambos contadores**.
- La pantalla de acceso muestra una cuenta atrás y deshabilita el formulario durante el bloqueo
  (respuesta HTTP `429` con cabecera `Retry-After`).

> 🔀 Para que el bloqueo por IP identifique correctamente al cliente cuando hay un proxy
> delante, declara su red en `K8DASH_TRUSTED_PROXIES` (ver [Seguridad](Seguridad)).

### Cambiar la contraseña o el usuario

Los cambios sensibles exigen confirmar la **contraseña actual**:

- cambiar la contraseña,
- cambiar el nombre de usuario,
- **desactivar** la autenticación,
- migrar a **OIDC**.

El campo **Contraseña actual** aparece automáticamente en el formulario cuando el método
activo es usuario y contraseña. Así, aunque alguien robara tu cookie de sesión, no podría
cambiar tus credenciales ni dejarte fuera del dashboard.

---

## Método 2 - Proveedor externo (OIDC + OAuth2)

Delega la autenticación en tu **proveedor de identidad**: Keycloak, Authentik, Google,
Microsoft Entra ID, Okta, Auth0, GitLab, etc. K8Dash usa **OpenID Connect** con *discovery*
automático (lee `<issuer>/.well-known/openid-configuration`), por lo que solo necesitas el
*issuer*, el *client ID* y el *client secret*.

### Cómo funciona el flujo

1. El usuario pulsa "Iniciar sesión con el proveedor" y K8Dash lo **redirige al IdP**.
2. El usuario se autentica en el IdP y este **vuelve** a K8Dash (a la *redirect URL*) con un
   código.
3. K8Dash **canjea** el código por tokens (canal seguro servidor-a-servidor) y **valida** el
   `id_token`:
   - **verifica su firma criptográfica** contra el **JWKS** publicado por el proveedor,
   - comprueba `issuer`, `audience`, expiración y `nonce`,
   - aplica las **listas blancas** (emails/grupos) si las has definido.
4. Si todo es correcto, se crea la sesión.

> 🔐 **Requisito:** la **Issuer URL debe usar `https://`**. Solo se admite `http://` hacia
> `localhost` (desarrollo). Si tu IdP interno no tiene TLS y aceptas el riesgo, puedes
> arrancar con `K8DASH_OIDC_ALLOW_INSECURE_ISSUER=1` (ver [Seguridad](Seguridad)).

### Opciones del formulario OIDC

| Campo | Obligatorio | Descripción |
|-------|:-----------:|-------------|
| **Issuer URL** | ✅ | URL base del proveedor (para el *discovery*). P. ej. `https://accounts.google.com` o `https://idp.example.com/realms/mi-realm`. |
| **Client ID** | ✅ | Identificador de la aplicación/cliente registrada en el IdP. |
| **Client Secret** | ➖ | Secreto del cliente proporcionado por el IdP. Al editar, déjalo **en blanco para conservar** el guardado. |
| **Redirect URL** | ➖ | URL de callback registrada en el IdP. Si se deja vacía, se deduce automáticamente como `https://TU-DOMINIO/api/auth/oidc/callback`. |
| **Scopes** | ➖ | Separados por espacios. Por defecto: `openid profile email`. Añade `groups` si vas a filtrar por grupos. `openid` se incluye siempre. |
| **Emails permitidos** | ➖ | Lista separada por comas. Si se deja vacía, **cualquier** usuario autenticado por el IdP puede entrar. |
| **Grupos permitidos** | ➖ | Lista separada por comas. Requiere que el IdP incluya el claim de grupos en el `id_token`. |
| **Claim de grupos** | ➖ | Nombre del claim del `id_token` que contiene los grupos. Por defecto: `groups`. |

> 🔑 **La Redirect URL / callback es siempre:** `https://TU-DOMINIO/api/auth/oidc/callback`
> Debes registrarla **exactamente** en tu IdP. Usa `https://` (no `http://`) en producción.

### Pasos generales

1. En tu IdP, crea una **aplicación / cliente OAuth2-OIDC** de tipo *Web / Confidential*
   (con client secret).
2. Registra la **Redirect URI**: `https://TU-DOMINIO/api/auth/oidc/callback`.
3. Copia el **Issuer URL**, el **Client ID** y el **Client Secret**.
4. En K8Dash: **Configuración → Seguridad y acceso → Proveedor externo (OIDC)** y rellena los
   campos.
5. *(Opcional)* Restringe el acceso con **Emails permitidos** o **Grupos permitidos** (para
   grupos, añade el scope `groups` y, si tu IdP usa otro nombre de claim, ajústalo en **Claim
   de grupos**).
6. **Guardar configuración** y probar el inicio de sesión.

---

## 🧩 Ejemplos por proveedor de identidad

En todos los casos, la **Redirect URI** a registrar es:
`https://TU-DOMINIO/api/auth/oidc/callback`.

### 🟣 Keycloak

1. En tu *realm*, ve a **Clients → Create client**.
   - *Client type:* **OpenID Connect**. *Client ID:* `k8dash`.
   - Activa **Client authentication** (cliente confidencial) y **Standard flow**.
   - **Valid redirect URIs:** `https://TU-DOMINIO/api/auth/oidc/callback`.
2. En la pestaña **Credentials** copia el **Client Secret**.
3. *(Grupos, opcional)* En **Client scopes** añade/crea un *mapper* de tipo **Group Membership**
   con *Token Claim Name* = `groups` (marca *Add to ID token*).

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://keycloak.example.com/realms/MI-REALM` |
| Client ID | `k8dash` |
| Client Secret | *(el copiado en Credentials)* |
| Scopes | `openid profile email groups` |
| Claim de grupos | `groups` |

### 🟠 Authentik

1. **Applications → Providers → Create → OAuth2/OpenID Provider.**
   - *Client type:* **Confidential**.
   - **Redirect URIs:** `https://TU-DOMINIO/api/auth/oidc/callback`.
   - Signing key: la que uses por defecto.
2. Crea la **Application** y asóciala al provider.
3. Copia **Client ID** y **Client Secret** del provider.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://authentik.example.com/application/o/k8dash/` |
| Client ID | *(del provider)* |
| Client Secret | *(del provider)* |
| Scopes | `openid profile email` (añade `groups` si defines un scope de grupos) |

> El *issuer* exacto de Authentik aparece en el provider como **OpenID Configuration Issuer**.

### 🔵 Google (Google Cloud / Workspace)

1. En [Google Cloud Console](https://console.cloud.google.com/) → **APIs y servicios →
   Credenciales → Crear credenciales → ID de cliente de OAuth**.
   - *Tipo de aplicación:* **Aplicación web**.
   - **URIs de redireccionamiento autorizados:** `https://TU-DOMINIO/api/auth/oidc/callback`.
2. Copia el **ID de cliente** y el **Secreto de cliente**.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://accounts.google.com` |
| Client ID | `xxxxxxxx.apps.googleusercontent.com` |
| Client Secret | *(el secreto de cliente)* |
| Scopes | `openid profile email` |
| Emails permitidos | *(recomendado)* tus emails: `ana@tuempresa.com, bob@tuempresa.com` |

> Google no expone grupos en el `id_token` por defecto; usa **Emails permitidos** para
> restringir el acceso.

### 🟦 Microsoft Entra ID (Azure AD)

1. **Azure Portal → Microsoft Entra ID → App registrations → New registration.**
   - **Redirect URI** (tipo *Web*): `https://TU-DOMINIO/api/auth/oidc/callback`.
2. En **Certificates & secrets** crea un **client secret** y copia su valor.
3. Anota el **Application (client) ID** y el **Directory (tenant) ID**.
4. *(Grupos, opcional)* En **Token configuration → Add groups claim**, añade los grupos al
   token de ID.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://login.microsoftonline.com/TENANT_ID/v2.0` |
| Client ID | *(Application/client ID)* |
| Client Secret | *(el secreto creado)* |
| Scopes | `openid profile email` |
| Claim de grupos | `groups` (si activaste el groups claim) |

### 🟢 Okta

1. **Admin → Applications → Create App Integration → OIDC - OpenID Connect → Web Application.**
   - **Sign-in redirect URIs:** `https://TU-DOMINIO/api/auth/oidc/callback`.
2. Copia **Client ID** y **Client secret**.
3. *(Grupos, opcional)* Añade un *claim* `groups` en el *Authorization Server*.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://TU-DOMINIO.okta.com` (o `https://TU-DOMINIO.okta.com/oauth2/default`) |
| Client ID | *(el de la app)* |
| Client Secret | *(el de la app)* |
| Scopes | `openid profile email` (añade `groups` si lo configuras) |
| Claim de grupos | `groups` |

### 🟧 Auth0

1. **Dashboard → Applications → Create Application → Regular Web Application.**
   - En **Settings → Allowed Callback URLs:** `https://TU-DOMINIO/api/auth/oidc/callback`.
2. Copia **Client ID** y **Client Secret**.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://TU-TENANT.eu.auth0.com/` (incluye la barra final) |
| Client ID | *(el de la app)* |
| Client Secret | *(el de la app)* |
| Scopes | `openid profile email` |

### 🦊 GitLab (como IdP OIDC)

1. **Preferences/Group → Applications → Add new application.**
   - **Redirect URI:** `https://TU-DOMINIO/api/auth/oidc/callback`.
   - **Scopes:** marca `openid`, `profile`, `email`.
2. Copia el **Application ID** (Client ID) y el **Secret**.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://gitlab.com` (o la URL de tu GitLab autoalojado) |
| Client ID | *(Application ID)* |
| Client Secret | *(Secret)* |
| Scopes | `openid profile email` |

---

## Restricción de acceso por email o grupo

Por defecto, **cualquier** usuario que autentique tu IdP puede entrar. Para limitarlo:

- **Emails permitidos:** lista de correos concretos, separados por comas. Solo esos usuarios
  entran. Es la opción más sencilla y compatible con todos los proveedores.
- **Grupos permitidos:** lista de grupos, separados por comas. Requiere que el `id_token`
  incluya el claim de grupos (añade el scope `groups` y configura el *mapper* en tu IdP). Si tu
  IdP usa un nombre de claim distinto (p. ej. `roles`), indícalo en **Claim de grupos**.

> Si defines ambas listas, se concede acceso cuando el usuario coincide con **cualquiera** de
> ellas (email permitido **o** pertenencia a un grupo permitido).

---

## Duración de la sesión

- Las sesiones caducan a las **12 h** y se **renuevan automáticamente** mientras usas el
  dashboard: en la práctica, solo se cierran tras 12 h de **inactividad**.
- Puedes ajustarlo con `K8DASH_SESSION_TTL` (p. ej. `8h`, `30m`). El valor `0` mantiene el
  comportamiento de versiones anteriores: sesiones que **no caducan**.
- La cookie va firmada con HMAC-SHA256, es `HttpOnly` y `SameSite=Lax`, y se marca `Secure`
  bajo HTTPS.
- Cada navegador nuevo pedirá credenciales la primera vez.

### Cerrar todas las sesiones

En **Configuración → Seguridad y acceso** dispones del botón **Cerrar todas las sesiones**:
invalida de golpe todas las sesiones abiertas en cualquier navegador, dispositivo y réplica
del dashboard. **Tu sesión actual se conserva.**

Úsalo si sospechas que una cookie ha sido robada o si alguien ha dejado la sesión abierta en
un equipo compartido.

> La cookie se marca como `Secure` cuando la petición llega por HTTPS (directamente o a
> través de un **proxy de confianza** que fije `X-Forwarded-Proto: https`; ver
> `K8DASH_TRUSTED_PROXIES` en [Seguridad](Seguridad)). **Sirve el dashboard tras TLS en
> producción.**

---

## Proteger la configuración inicial

Mientras la autenticación **aún no está configurada**, cualquiera con acceso de red podría
activarla con sus propias credenciales. Para blindar esa ventana, arranca K8Dash con:

```bash
export K8DASH_SETUP_TOKEN="$(openssl rand -hex 24)"
```

El formulario de **Seguridad y acceso** pedirá entonces ese token antes de permitir
configurar la autenticación por primera vez. Puedes retirar la variable una vez el login
esté activo.

> Si no defines esta variable, la configuración inicial funciona igual que en versiones
> anteriores.

---

## Desactivar el login

- Desde los ajustes: **Configuración → Seguridad y acceso → Desactivada → Guardar**.
- En caso de bloqueo (contraseña olvidada, IdP caído), usa la variable de emergencia
  `K8DASH_AUTH_DISABLED=1` al arrancar para volver a acceder **sin login** y reconfigurar el
  acceso (ver [Configuración](Configuracion)).

---

## Solución de problemas de OIDC

| Síntoma | Causa habitual / solución |
|---------|---------------------------|
| *"el emisor del token no coincide"* | La **Issuer URL** no coincide con el `iss` del token. Cópiala tal cual del *discovery* del IdP (respeta o quita la barra final según indique). |
| *"la audiencia del token no coincide"* | El **Client ID** de K8Dash no coincide con el registrado en el IdP. |
| *"La Issuer URL debe usar https://"* | Por seguridad se exige TLS en el *issuer*. Usa `https://`, o `K8DASH_OIDC_ALLOW_INSECURE_ISSUER=1` si es un IdP interno sin TLS y aceptas el riesgo. |
| *"no se pudo verificar la firma del token del proveedor"* | El IdP no publica un `jwks_uri` alcanzable, o usa un algoritmo no soportado. Comprueba que el *discovery* incluya `jwks_uri` y que K8Dash pueda acceder a esa URL. Como último recurso: `K8DASH_OIDC_SKIP_SIGNATURE_VERIFY=1`. |
| *"el issuer publicado por el proveedor no coincide"* | El campo `issuer` del documento de *discovery* difiere del configurado. Copia exactamente el que publica el IdP. |
| *"el nonce del token no coincide"* | El IdP no devuelve el claim `nonce`. Asegúrate de que lo propague en el `id_token`. |
| *"el flujo de acceso ha caducado"* | Han pasado más de 10 min entre iniciar el login y volver del IdP. Vuelve a intentarlo. |
| Redirección falla / *redirect_uri mismatch* | La **Redirect URI** registrada en el IdP no es exactamente `https://TU-DOMINIO/api/auth/oidc/callback`. |
| No se aplica el filtro por **grupos** | Falta el scope `groups` o el claim tiene otro nombre: ajústalo en **Claim de grupos**. |
| *"no se pudo contactar con el proveedor"* | El servidor de K8Dash no alcanza el *issuer* (red/DNS/firewall) o el *discovery* no responde. |

Más ayuda en [Solución de problemas](Solucion-de-Problemas).

---

## Siguiente paso

- Endurece el servidor (CORS, cabeceras, CSRF, sesiones): [🛡️ Seguridad](Seguridad).
- Sirve el dashboard con HTTPS y dominio propio: [Exposición con Ingress y TLS](Exposicion-Ingress).
- Lista de comprobación integral: [🚀 Despliegue en producción](Despliegue-Produccion).
- Otras preferencias de la interfaz: [Configuración del dashboard](Configuracion-Dashboard).
