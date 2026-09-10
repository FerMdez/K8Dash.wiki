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
| **Por IP** | 5 intentos fallidos desde la misma dirección | 5 min, duplicándose en cada fallo posterior (hasta 24h) |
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

### 🔑 Verificación en dos pasos (2FA)

Con el acceso por **usuario y contraseña** puedes añadir de forma **opcional** un **segundo
factor de autenticación (2FA)**: además de la contraseña, al iniciar sesión se pide un código
temporal generado por una app de tu móvil. Así, aunque alguien conozca tu contraseña, no podrá
entrar sin ese código.

**¿Qué es y para qué sirve?** Es un código de **6 dígitos que cambia cada 30 segundos**
(estándar **TOTP**), generado por una aplicación de autenticación en tu teléfono. Es la
protección recomendada para cuentas con acceso administrativo al cluster. Compatible con las
apps más habituales:

- **Google Authenticator**
- **Microsoft Authenticator**
- **Authy**
- **1Password**, **Bitwarden**, y cualquier otra app compatible con TOTP.

#### Cómo activarlo (paso a paso)

1. Ve a **Configuración → Seguridad y acceso** y pulsa **«Activar 2FA»**.
2. Abre tu app de autenticación y **escanea el código QR** que aparece. Si no puedes escanear,
   introduce la **clave** mostrada de forma manual en la app (botón *Copiar clave*).
3. La app empezará a mostrar un **código de 6 dígitos**. Escríbelo en el campo **Código de
   verificación** y pulsa **«Activar 2FA»**.
   - El dashboard **valida el código antes de activar** el 2FA, de modo que te aseguras de que
     la app está bien configurada **antes** de aplicarlo (si el código es incorrecto, no se
     activa nada).
4. Se te mostrarán unos **códigos de respaldo**. ⚠️ **Guárdalos en un lugar seguro**: te
   permitirán acceder al dashboard si **pierdes tu móvil o la app**. Puedes **copiarlos** o
   **descargarlos** en ese momento. **Se muestran una sola vez** y no podrás volver a verlos.
   Cada código de respaldo es de **un solo uso**.

#### Cómo usarlo al iniciar sesión

1. Introduce tu **usuario y contraseña** como siempre.
2. Se te pedirá el **código de verificación**: ábrelo en tu app de autenticación y escríbelo.
3. *(Opcional)* Marca **«No volver a solicitar el código en este dispositivo»** para que ese
   navegador recuerde el equipo durante **30 días** y no te pida el 2FA en cada acceso. Útil en
   tu ordenador personal; **no** lo marques en equipos compartidos.
4. Si **perdiste tu móvil**, pulsa **«¿Has perdido tu dispositivo? Usa un código de respaldo»**
   e introduce uno de los códigos que guardaste al activar el 2FA.

#### Gestión posterior

En **Configuración → Seguridad y acceso** (con el 2FA activado):

| Acción | Descripción |
|--------|-------------|
| **Regenerar códigos de respaldo** | Genera un juego **nuevo** (los anteriores dejan de funcionar). Requiere tu **contraseña actual**. Se muestran una sola vez. |
| **Desactivar 2FA** | Quita el segundo factor. Requiere tu **contraseña actual**. |

> 🔒 El secreto se guarda en el `Secret` de Kubernetes junto al resto de la configuración de
> acceso, y los **códigos de respaldo se almacenan hasheados** (nunca en claro), igual que la
> contraseña. Al usar **«Cerrar todas las sesiones»** se invalidan también los dispositivos
> recordados con «No volver a solicitar el código». Si **cambias el nombre de usuario**, el 2FA
> se restablece (deberás volver a configurarlo con el usuario nuevo). El 2FA aplica **solo** al
> modo usuario/contraseña; con **OIDC** el segundo factor lo gestiona tu proveedor de identidad.

> 💡 **¿Perdiste el móvil y también los códigos de respaldo?** Como último recurso, un
> administrador puede arrancar el dashboard con `K8DASH_AUTH_DISABLED=1` para acceder sin login
> y reconfigurar el acceso (ver [Desactivar el login](#desactivar-el-login)).

---

## Método 2 - Proveedor externo (OIDC + OAuth2)

Delega la autenticación en tu **proveedor de identidad**: Keycloak, Authentik, Google,
Microsoft Entra ID, Okta, Auth0, GitLab, etc. K8Dash usa **OpenID Connect** con *discovery*
automático (lee `<issuer>/.well-known/openid-configuration`), por lo que solo necesitas el
*issuer*, el *client ID* y el *client secret*.

### Cómo funciona el flujo

1. El usuario pulsa "Continuar con el proveedor de identidad" y K8Dash lo **redirige al IdP**.
2. El usuario se autentica en el IdP y este **vuelve** a K8Dash (a la *redirect URL*) con un
   código.
3. K8Dash **canjea** el código por tokens (canal seguro servidor-a-servidor) y **valida** el
   `id_token`:
   - **verifica su firma criptográfica** contra el **JWKS** publicado por el proveedor,
   - comprueba `issuer`, `audience`, expiración y `nonce`,
   - aplica las **listas blancas** (emails/grupos) si las has definido.
4. Si todo es correcto, se crea la sesión y se guarda el **`refresh_token`** para poder
   renovarla más adelante sin volver a mostrar la pantalla del proveedor
   (ver [Sesión OIDC de larga duración](#-sesión-oidc-de-larga-duración-refresh_token)).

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
| **Scopes** | ➖ | Separados por espacios. Por defecto: `openid profile email`. Añade `groups` si vas a filtrar por grupos. `openid` se incluye siempre, y `offline_access` se añade **solo** si tu IdP lo declara en su *discovery*. |
| **Emails permitidos** | ➖ | Lista separada por comas. Si se deja vacía, **cualquier** usuario autenticado por el IdP puede entrar. |
| **Grupos permitidos** | ➖ | Lista separada por comas. Requiere que el IdP incluya el claim de grupos en el `id_token`. |
| **Claim de grupos** | ➖ | Nombre del claim del `id_token` que contiene los grupos. Por defecto: `groups`. |

> 🔑 **La Redirect URL / callback es siempre:** `https://TU-DOMINIO/api/auth/oidc/callback`
> Debes registrarla **exactamente** en tu IdP. Usa `https://` (no `http://`) en producción.

### Pasos generales

1. En tu IdP, crea una **aplicación / cliente OAuth2-OIDC** de tipo *Web / Confidential*
   (con client secret).
2. Habilita los ***grant types*** necesarios (ver el apartado siguiente):
   - **Authorization Code** (obligatorio),
   - **Refresh Token** (**muy recomendable**: sin él la sesión no se renueva sola).
3. Registra la **Redirect URI**: `https://TU-DOMINIO/api/auth/oidc/callback`.
4. Copia el **Issuer URL**, el **Client ID** y el **Client Secret**.
5. En K8Dash: **Configuración → Seguridad y acceso → Proveedor externo (OIDC)** y rellena los
   campos.
6. *(Opcional)* Restringe el acceso con **Emails permitidos** o **Grupos permitidos** (para
   grupos, añade el scope `groups` y, si tu IdP usa otro nombre de claim, ajústalo en **Claim
   de grupos**).
7. **Guardar configuración** y probar el inicio de sesión.

---

## 🔑 Grant types que hay que habilitar en el IdP

Esta es la pregunta que más dudas genera. Resumen:

| Grant type | ¿Necesario? | Para qué lo usa K8Dash |
|------------|:-----------:|------------------------|
| **Authorization Code** (`authorization_code`) | ✅ **Obligatorio** | Es el flujo de acceso: el IdP devuelve un `code` que K8Dash canjea por tokens desde el servidor. |
| **Refresh Token** (`refresh_token`) | ✅ **Muy recomendable** | Renueva la sesión **en segundo plano**. **Sin este grant, al caducar la sesión (12h por defecto) vuelve a aparecer la pantalla "Continuar con el proveedor de identidad".** |
| **Implicit** | ❌ **No** | Obsoleto e inseguro. Déjalo **desactivado**. |
| **Password / Resource Owner** | ❌ **No** | K8Dash nunca ve la contraseña del usuario. Déjalo **desactivado**. |
| **Client Credentials** | ❌ **No** | Es para máquina-a-máquina, no aplica a un login de usuario. |
| **Device Code / JWT Bearer / SAML2 Bearer** | ❌ **No** | No se utilizan. |

> ✅ **Respuesta corta:** con solo **"Code"** activado el login funciona, pero la sesión
> **no puede renovarse sola**. Activa también **"Refresh Token"** para que el dashboard
> mantenga la sesión abierta sin volver a pasar por la pantalla del proveedor.

### El scope `offline_access`

Algunos proveedores (**Microsoft Entra ID**, **Auth0**, **Okta**, **WSO2 Identity Server**)
exigen además el scope **`offline_access`** para entregar el `refresh_token`.

K8Dash lo gestiona **automáticamente**: lee el *discovery* del proveedor
(`/.well-known/openid-configuration`) y añade `offline_access` a la petición **solo si el IdP
lo declara** en `scopes_supported`. Así no hay que tocar nada y se evita el error
`invalid_scope` con los proveedores que no lo soportan.

> Si tu IdP obliga a **declarar explícitamente** los scopes permitidos por cliente (Okta,
> Auth0), asegúrate de **autorizar `offline_access`** en la configuración de la aplicación.

---

## 🔄 Sesión OIDC de larga duración (`refresh_token`)

### El problema

La cookie de sesión de K8Dash dura **12h** y se renueva sola **mientras estás usando** el
dashboard. Pero si cierras el navegador y vuelves al día siguiente, esa cookie ya ha muerto:
antes, el resultado era volver a ver la pantalla *"Continuar con el proveedor de identidad"*,
aunque tu sesión en el IdP siguiera perfectamente viva.

### Cómo lo resuelve K8Dash

Se aplican **tres mecanismos en cascada**, del más transparente al más visible:

| # | Mecanismo | Qué ocurre |
|:-:|-----------|------------|
| 1 | **Cookie de sesión vigente** | Acceso inmediato. Además, si ya ha consumido la mitad de su vida, se renueva sola. |
| 2 | **Renovación con `refresh_token`** | El servidor canjea el `refresh_token` guardado por tokens nuevos contra el IdP, revalida el `id_token` y emite una sesión nueva. **El usuario no ve absolutamente nada.** |
| 3 | **SSO silencioso (`prompt=none`)** | Si no hay `refresh_token` utilizable, se redirige al IdP con `prompt=none`. Si sigues teniendo sesión abierta allí, vuelves autenticado sin pulsar nada; si no, el IdP responde `login_required` y **solo entonces** aparece la pantalla de acceso. |

**Resultado:** con "Refresh Token" habilitado en el IdP, el usuario deja de encontrarse la
pantalla del proveedor en su uso diario.

### Dónde se guarda el `refresh_token`

- En una cookie propia (`k8dash_oidc_rt`) **cifrada con AES-256-GCM** con una clave derivada
  del secreto de sesión que K8Dash persiste en el Secret `k8dash-auth`.
- La cookie es **`HttpOnly`** (ningún JavaScript puede leerla), `SameSite=Lax` y `Secure`
  bajo HTTPS. El navegador la custodia pero **no puede leer ni manipular** su contenido.
- Al ir cifrada en la cookie, **cualquier réplica** del dashboard puede usarla (todas
  comparten el secreto) sin necesidad de un almacén de sesiones compartido.

### Rotación del `refresh_token`

Muchos IdPs (Auth0, WSO2, Keycloak con rotación activada) **entregan un `refresh_token` nuevo
y anulan el anterior** en cada uso. K8Dash lo contempla:

- **Serializa** las renovaciones concurrentes: una ráfaga de peticiones del navegador produce
  **un único** canje contra el IdP, no decenas que se pisarían entre sí.
- Guarda siempre el token más reciente y **desliza la ventana** de caducidad.
- **Refresca de forma proactiva** el `refresh_token` de los usuarios activos, para que un
  token de vida corta (24h es el valor por defecto de WSO2) no caduque aunque entres a diario.

### Qué invalida la renovación

La sesión deja de renovarse sola (y vuelve a pedirse el acceso) cuando:

- el usuario pulsa **Cerrar sesión**;
- se usa **Cerrar todas las sesiones** (excepto en el propio navegador que la ejecuta);
- el IdP **revoca o caduca** el `refresh_token` (responde `invalid_grant`);
- el usuario **deja de cumplir** las listas blancas de emails/grupos (se revalida el
  `id_token` en cada renovación);
- se **cambia de proveedor o de Client ID**, o se sale del modo OIDC;
- se supera `K8DASH_OIDC_REFRESH_TTL` (**7 días** por defecto) sin usar el dashboard.

### 🚪 Reautenticación forzada: cerrar sesión y revocar de verdad

Hay dos acciones que deben **cortar el acceso de forma efectiva**, y no basta con borrar
cookies: si el usuario mantiene su sesión abierta en el IdP, el SSO silencioso volvería a
dejarle entrar de inmediato y la acción parecería no haber hecho nada.

Por eso K8Dash **marca el navegador** como *pendiente de autenticación explícita* cuando:

| Acción | Efecto |
|--------|--------|
| **Cerrar sesión** | Ese navegador queda marcado. |
| **Cerrar todas las sesiones** | **Todos** los navegadores quedan marcados (salvo aquel desde el que se ejecuta la acción). |

Mientras la marca está activa:

- **no** se renueva la sesión con el `refresh_token` (que además se borra),
- **no** se permite el SSO silencioso (`prompt=none`),
- al pulsar *"Continuar con el proveedor de identidad"* se envía **`prompt=login`** (y
  `max_age=0`) para que el IdP **pida credenciales de nuevo**, aunque el usuario siga
  autenticado allí.

La marca solo se retira cuando el usuario completa un **login interactivo**: el formulario de
usuario/contraseña, o la vuelta del IdP tras un flujo de acceso normal (no silencioso).

> 🔒 La marca viaja en la cookie `k8dash_reauth`, **firmada con HMAC** y `HttpOnly`. Su efecto
> es **restrictivo** (obliga a autenticarse, nunca concede acceso), así que borrarla no le
> sirve de nada a un atacante: la cookie de sesión y el `refresh_token` siguen invalidados por
> el *epoch* de la revocación.

> ⚠️ **Cerrar todas las sesiones no cierra la sesión del usuario en el IdP** (K8Dash no puede
> hacerlo: es un sistema ajeno). Lo que garantiza es que **nadie entra al dashboard sin
> autenticarse de nuevo**. Si además quieres terminar la sesión en el proveedor, hazlo desde
> su propia consola de administración.

### Variables de entorno relacionadas

| Variable | Por defecto | Descripción |
|----------|-------------|-------------|
| `K8DASH_OIDC_REFRESH` | `true` | Renovación de la sesión en segundo plano con el `refresh_token`. Ponlo a `0` para desactivarla. |
| `K8DASH_OIDC_REFRESH_TTL` | `7d` (`168h`) | Tiempo máximo que K8Dash conserva el `refresh_token`. Es el margen que puedes estar **sin entrar** antes de tener que volver a pasar por el IdP. `0` = sin límite propio (manda el IdP). |
| `K8DASH_OIDC_SILENT_LOGIN` | `true` | Reintento SSO silencioso (`prompt=none`) antes de mostrar la pantalla de acceso. `0` lo desactiva. |
| `K8DASH_SESSION_TTL` | `12h` | Duración de la cookie de sesión del dashboard. |

```bash
# Ejemplo: sesión de dashboard corta (más segura) pero renovación de una semana,
# de modo que el usuario no ve la pantalla del IdP en su uso diario.
export K8DASH_SESSION_TTL=4h
export K8DASH_OIDC_REFRESH_TTL=168h
```

> ⚖️ **Equilibrio recomendado:** un `K8DASH_SESSION_TTL` **corto** (4-12h) limita la ventana
> de uso de una cookie robada, mientras que el `refresh_token` mantiene la comodidad. En cada
> renovación se **revalida la identidad** contra el IdP, así que una cuenta deshabilitada
> pierde el acceso enseguida.

---

## 🧩 Ejemplos por proveedor de identidad

En todos los casos, la **Redirect URI** a registrar es:
`https://TU-DOMINIO/api/auth/oidc/callback`.

### Resumen rápido: grant types por proveedor

| Proveedor | Grant types a habilitar | ¿Requiere `offline_access`? |
|-----------|-------------------------|:---------------------------:|
| **WSO2 Identity Server** | `Code` + **`Refresh Token`** | ✅ Sí *(K8Dash lo añade solo)* |
| **Keycloak** | *Standard flow* (el refresco viene incluido) | ❌ No |
| **Authentik** | `authorization-code` + **`refresh-token`** | ❌ No |
| **Google** | *(implícito en "Aplicación web")* | ❌ No *(usa `access_type=offline`, automático)* |
| **Microsoft Entra ID** | *(implícito)* | ✅ Sí *(K8Dash lo añade solo)* |
| **Okta** | `Authorization Code` + **`Refresh Token`** | ✅ Sí *(autorízalo en la app)* |
| **Auth0** | *(implícito)* | ✅ Sí *(activa "Allow Offline Access" en la API)* |
| **GitLab** | *(implícito)* | ❌ No |

---

### 🟡 WSO2 Identity Server 7.x

> Es el caso más frecuente de "a las 12h me vuelve a salir la pantalla del proveedor":
> WSO2 **solo entrega `refresh_token` si el grant está habilitado**, y por defecto una
> aplicación nueva trae únicamente **Code**.

**1. Crear la aplicación**

**Console → Applications → New Application → Traditional Web Application**
(*Standard-Based → OpenID Connect*).

- *Name:* `K8Dash`.
- **Authorized redirect URLs:** `https://TU-DOMINIO/api/auth/oidc/callback`
  *(exactamente esta, sin barra final ni parámetros)*.

**2. Habilitar los grant types** ⚠️ **paso clave**

En la pestaña **Protocol** de la aplicación, en **Allowed grant types**, marca:

| Grant type | Marcar |
|------------|:------:|
| **Code** | ✅ **Sí** (obligatorio) |
| **Refresh Token** | ✅ **Sí** ← *sin esto la sesión NO se renueva* |
| Implicit | ❌ No |
| Password | ❌ No |
| Client Credentials | ❌ No |
| Device Code / JWT Bearer / SAML2 Bearer / IWA-NTLM | ❌ No |

En la misma pestaña **Protocol**:

- **Client authentication:** deja *Client secret basic* (aplicación confidencial).
- **PKCE → Mandatory:** puedes **desmarcarlo** (K8Dash usa un cliente confidencial con
  *client secret*, que ya protege el canje del código). Si tu política lo exige, déjalo
  marcado pero **desmarca "Support for PKCE 'Plain' transform algorithm"**.
- **Access token → Type:** `JWT` (o el que uses); **Access token expiry time:** p. ej. `3600`.
- **Refresh token → Expiry time:** por defecto **86400 s (24h)**. Si quieres que un usuario
  pueda estar varios días sin entrar y seguir sin ver la pantalla del IdP, **súbelo**
  (p. ej. `604800` = 7 días). Como K8Dash lo refresca de forma proactiva mientras usas el
  dashboard, con 24h ya basta para el uso diario.
- **Renew refresh token:** WSO2 **rota** el `refresh_token` en cada uso. K8Dash lo soporta
  (serializa las renovaciones y guarda siempre el último), así que puedes dejarlo activado.

**3. Scopes y claims**

En **User Attributes** de la aplicación, añade al menos: `email`, `username`/`sub` y, si vas a
filtrar por grupos, `groups` (o `roles`).

- WSO2 declara `offline_access` en su *discovery*, por lo que **K8Dash lo pide
  automáticamente**: no tienes que añadirlo a mano en el campo *Scopes*.

**4. Copiar credenciales**

En la pestaña **Protocol**, copia **Client ID** y **Client Secret**.

**En K8Dash:**

| Campo | Valor |
|-------|-------|
| Issuer URL | `https://TU-WSO2:9443/oauth2/token` |
| Client ID | *(el de la aplicación)* |
| Client Secret | *(el de la aplicación)* |
| Scopes | `openid profile email` *(añade `groups` si filtras por grupos)* |
| Claim de grupos | `groups` |

> ⚠️ **El issuer de WSO2 no es la URL de la consola.** Compruébalo abriendo
> `https://TU-WSO2:9443/oauth2/token/.well-known/openid-configuration` y copiando **el valor
> exacto del campo `"issuer"`** que aparece en el JSON. En despliegues *multi-tenant* suele ser
> `https://TU-WSO2:9443/t/TU-TENANT/oauth2/token`.

> 🔐 Si tu WSO2 usa un **certificado autofirmado**, el servidor de K8Dash debe confiar en él
> (monta la CA en el contenedor y añádela al *trust store* del sistema); de lo contrario el
> *discovery* fallará con *"no se pudo contactar con el proveedor"*.

### 🟣 Keycloak

1. En tu *realm*, ve a **Clients → Create client**.
   - *Client type:* **OpenID Connect**. *Client ID:* `k8dash`.
   - Activa **Client authentication** (cliente confidencial) y **Standard flow**.
   - **Valid redirect URIs:** `https://TU-DOMINIO/api/auth/oidc/callback`.
2. En la pestaña **Credentials** copia el **Client Secret**.
3. *(Grupos, opcional)* En **Client scopes** añade/crea un *mapper* de tipo **Group Membership**
   con *Token Claim Name* = `groups` (marca *Add to ID token*).

**Grant types:** basta con **Standard flow** activado; Keycloak entrega el `refresh_token`
sin necesidad de pedir `offline_access`. Deja **Implicit flow** y **Direct access grants**
desactivados.

**Duración de la renovación:** el límite real lo marca la **SSO Session Idle** del realm
(*Realm settings → Sessions*, 30 min por defecto). Súbela si quieres sesiones de varios días,
o activa **Offline access** si prefieres un token independiente de la sesión SSO.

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

**Grant types:** en el provider, **Allowed grant types** debe incluir `authorization-code` y
**`refresh-token`**. Ajusta también **Token validity** → *Refresh Token validity* (`days=30`
por defecto) según cuánto quieras que dure la renovación.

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

**Grant types:** no hay que configurarlos; el tipo *Aplicación web* ya habilita el flujo de
código. Google entrega el `refresh_token` gracias al parámetro `access_type=offline` que
**K8Dash envía automáticamente**.

> ℹ️ Google solo devuelve el `refresh_token` la **primera vez** que el usuario autoriza la
> aplicación. Si estás depurando y necesitas uno nuevo, revoca el acceso en
> [myaccount.google.com/permissions](https://myaccount.google.com/permissions) y vuelve a entrar.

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

**Grant types:** una *Web app* con Redirect URI de tipo **Web** ya usa el flujo de código.
Entra ID **exige el scope `offline_access`** para entregar `refresh_token`: **K8Dash lo añade
automáticamente** al detectarlo en el *discovery*. En **API permissions** verifica que estén
concedidos `openid`, `profile`, `email` y `offline_access` (permisos delegados de
*Microsoft Graph*).

> ⚠️ **No marques** "Access tokens" ni "ID tokens" en *Authentication → Implicit grant*: ese
> flujo está obsoleto y K8Dash no lo utiliza.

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

**Grant types:** en **General → Grant type**, marca **Authorization Code** y
**Refresh Token**. Además, en **Security → API → Authorization Servers → *(tu servidor)* →
Scopes**, comprueba que **`offline_access`** esté habilitado, y en **Access Policies** que la
regla aplicable permita el grant *Refresh Token*.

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

**Grant types:** en **Settings → Advanced Settings → Grant Types**, deja marcados
**Authorization Code** y **Refresh Token**. Para que emita el token, activa además
**Allow Offline Access** en **Applications → APIs → *(tu API)* → Settings**.

**Rotación:** si activas *Refresh Token Rotation*, K8Dash lo soporta sin más (guarda siempre
el último token entregado).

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

**Grant types:** GitLab usa el flujo de código y entrega `refresh_token` sin configuración
extra. **No marques** *"Confidential"* como desactivado: K8Dash es un cliente confidencial.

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

- Las sesiones caducan a las **12h** y se **renuevan automáticamente** mientras usas el
  dashboard: en la práctica, solo se cierran tras 12h de **inactividad**.
- Puedes ajustarlo con `K8DASH_SESSION_TTL` (p. ej. `8h`, `30m`). El valor `0` mantiene el
  comportamiento de versiones anteriores: sesiones que **no caducan**.
- La cookie va firmada con HMAC-SHA256, es `HttpOnly` y `SameSite=Lax`, y se marca `Secure`
  bajo HTTPS.
- Cada navegador nuevo pedirá credenciales la primera vez.
- **En modo OIDC**, cuando la cookie caduca la sesión se **reconstruye en segundo plano** con
  el `refresh_token` del proveedor: el usuario no vuelve a ver la pantalla del IdP. Consulta
  [Sesión OIDC de larga duración](#-sesión-oidc-de-larga-duración-refresh_token).

### Cerrar todas las sesiones

En **Configuración → Seguridad y acceso** dispones del botón **Cerrar todas las sesiones**:
invalida de golpe todas las sesiones abiertas en cualquier navegador, dispositivo y réplica
del dashboard. **Tu sesión actual se conserva.**

Los demás navegadores quedan obligados a **iniciar sesión manualmente**: se les invalidan la
cookie de sesión y el `refresh_token`, y se les bloquea el acceso silencioso, de modo que
tendrán que pasar por la pantalla de acceso (y por la del IdP, que les pedirá credenciales de
nuevo). Ver [Reautenticación forzada](#-reautenticación-forzada-cerrar-sesión-y-revocar-de-verdad).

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

### 🚧 Página de error al iniciar sesión con OIDC

Cuando el flujo OIDC **no puede ni siquiera arrancar** (K8Dash no consigue el *discovery* del
IdP al pulsar «Continuar con el proveedor de identidad»), en lugar de un JSON crudo el
dashboard muestra una **página de error con su mismo aspecto**. Todo el contenido se
**renderiza en el servidor**, así que se ve completa aunque la CSP estricta bloquee scripts en
línea. La página:

- Se muestra en **español o inglés**: el idioma inicial se elige por el navegador
  (`Accept-Language`), con **inglés por defecto**, y un pequeño script la **re-traduce** al
  idioma que el usuario tenga guardado en el dashboard (`localStorage`) si existe (puede estar
  vacío antes de iniciar sesión). Adopta el tema oscuro por defecto (respeta
  `prefers-color-scheme` y el tema guardado si lo hay).
- **Destaca el código de error** relevante: el estado devuelto por el IdP (p. ej. `503`)
  cuando se conoce, o el código HTTP del dashboard (`502`/`503`) en caso contrario.
- Muestra el **Issuer URL** configurado y el **detalle técnico** del error, con un botón para
  **copiar** toda la información (útil para abrir una incidencia) y otro para **reintentar**.

El mensaje típico `no se pudo iniciar OIDC: discovery OIDC devolvió estado 503` significa que
**el propio IdP** respondió con un `503` (caído o en mantenimiento). Las causas probables se
listan en la propia página y en [Solución de problemas](Solucion-de-Problemas).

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
| *"no se pudo contactar con el proveedor"* | El servidor de K8Dash no alcanza el *issuer* (red/DNS/firewall) o el *discovery* no responde. Con certificados autofirmados, añade la CA al *trust store* del contenedor. |
| **Pasadas unas horas vuelve a salir "Continuar con el proveedor de identidad"** | El IdP no está entregando `refresh_token`. **Habilita el grant `Refresh Token`** en la aplicación del IdP (en WSO2 está desactivado por defecto). Verifica en los logs de K8Dash si aparece *"el proveedor no devolvió refresh_token"*. |
| *"el proveedor rechazó el refresh_token"* (en el log) | El `refresh_token` ha caducado o ha sido revocado en el IdP. Sube su tiempo de vida en el proveedor (en WSO2: *Refresh token expiry time*, 24h por defecto) o la *SSO Session Idle* en Keycloak. |
| `invalid_scope` al iniciar sesión | El IdP declara `offline_access` en su *discovery* pero no lo tiene autorizado para este cliente. Autorízalo en la aplicación (Okta/Auth0) o desactiva la renovación con `K8DASH_OIDC_REFRESH=0`. |
| Se entra solo sin poder cambiar de usuario | Es el SSO silencioso: sigues teniendo sesión abierta en el IdP. Usa **Cerrar sesión** en el dashboard: se te pedirán credenciales de nuevo aunque el IdP siga con tu sesión abierta. Si quieres desactivarlo del todo, arranca con `K8DASH_OIDC_SILENT_LOGIN=0`. |
| *"Cerrar todas las sesiones" parece no expulsar a nadie* | Comprueba que el dashboard esté actualizado: en versiones anteriores el SSO silencioso volvía a admitir de inmediato a los navegadores revocados. Ahora se les exige un inicio de sesión **explícito**. |
| Bucle de redirecciones al entrar | Debería ser imposible (el intento silencioso se consume una sola vez por pestaña). Si ocurre, desactívalo con `K8DASH_OIDC_SILENT_LOGIN=0` y revisa que el IdP devuelva `error=login_required` ante `prompt=none`. |

Más ayuda en [Solución de problemas](Solucion-de-Problemas).

---

## Siguiente paso

- Endurece el servidor (CORS, cabeceras, CSRF, sesiones): [🛡️ Seguridad](Seguridad).
- Sirve el dashboard con HTTPS y dominio propio: [Exposición con Ingress y TLS](Exposicion-Ingress).
- Lista de comprobación integral: [🚀 Despliegue en producción](Despliegue-Produccion).
- Otras preferencias de la interfaz: [Configuración del dashboard](Configuracion-Dashboard).
