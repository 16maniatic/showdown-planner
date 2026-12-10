# Showdown Planner — Verificación por email y seguridad de cuentas

> Registro con verificación por email, verificación de cada inicio de sesión con un código, inicio de sesión con Google o Discord, recuperación y cambio de contraseña, cambio de email y borrado de cuenta, según el código desplegado en **https://showdownplanner.com**. Sin claves, secretos ni datos privados.

---

## 1. Resumen

| Flujo | Qué recibe el usuario por email | Validez | Intentos |
|---|---|---|---|
| Registro | Enlace de verificación | 15 min (el registro pendiente se guarda 24 h para poder reenviarlo) | 5 contraseñas erróneas al confirmar |
| Inicio de sesión | Código de 6 dígitos | 10 min | 5 por código, 10 por inicio de sesión aunque se reenvíe |
| Olvidé mi contraseña | Enlace de restablecimiento | 15 min, un solo uso | — |
| Cambio de contraseña (con sesión) | Código de 6 dígitos | 10 min | 5 por código |
| Cambio de email | Enlace a la nueva dirección + aviso a la antigua (sin contraseña: antes, un código a la actual) | 15 min (enlace); 7 días (deshacer) | — (código: 5) |
| Borrado de cuenta | Código de 6 dígitos | 10 min | 5 por código |
| Avisos de seguridad | Contraseña cambiada, email cambiado, cuenta borrada, cuenta de Google o Discord vinculada o desvinculada | — | — |
| Google / Discord | Ningún código para entrar en una cuenta ya vinculada o crear una nueva (el proveedor ya ha comprobado la identidad); si su email verificado ya tiene cuenta, código de 6 dígitos a esa cuenta para vincularla, y al terminar un aviso | Elegir username: 10 min · vinculación pendiente: 15 min (código 10 min) | 5 por código |

| Desvincular Google / Discord (Settings) | Código de 6 dígitos y, al terminar, un aviso | 10 min | 5 por código |

Todos los emails se envían en el **idioma de la cuenta** (`User.preferredLanguage`: inglés, que es el valor por defecto, o español), en texto plano y HTML, desde una dirección del dominio **showdownplanner.com**. El enlace de registro, que sale antes de que exista la cuenta, va en el idioma en el que se rellenó el formulario (`PendingRegistration.language`), y el aviso de "ya tienes cuenta" va en el idioma de la cuenta que ya existe, no en el del formulario. Los 16 correos comparten una única plantilla con los colores de la web (ver [§8 Diseño de los correos](#diseño-de-los-correos)).

---

## 2. Registro

### 2.1 Formulario

| Campo | Reglas |
|---|---|
| Username | 3–20 caracteres; solo letras, números, `-` y `_`. Único sin distinguir mayúsculas. No se puede cambiar después. |
| Email | Formato válido, máx. 254 caracteres, se guarda en minúsculas. Se rechazan los **dominios de email desechables** (también sus subdominios). |
| Contraseña | 8–128 caracteres, al menos una letra y un número. |
| Edad | Casilla obligatoria "tengo 14 años o más" (art. 7 LOPDGDD). No se pide la fecha de nacimiento. |
| Anti-bots | **Cloudflare Turnstile** obligatorio y un campo trampa (*honeypot*) oculto. |

### 2.2 Flujo (`POST /api/auth/register`)

```
Formulario ─► honeypot ─► Turnstile ─► validación ─► dominio desechable ─► username libre
          ─► hash argon2id de la contraseña (siempre, para igualar tiempos)
          ─► ¿el email ya tiene cuenta?
                 sí → email "ya tienes una cuenta" (no se crea nada)
                 no → PendingRegistration + email con enlace de verificación
          ─► respuesta 202 "verification_sent" (idéntica en ambos casos)
```

- **No se crea el `User` hasta verificar**: mientras tanto existe un `PendingRegistration` con la contraseña ya hasheada y el hash del token.
- El username queda **reservado solo mientras el enlace es válido** (15 min).
- La respuesta es **la misma** tanto si el email ya tiene cuenta como si no, así que el formulario no sirve para averiguar qué emails están registrados. Decir que un username está ocupado sí está permitido, porque los perfiles son públicos.
- Si un bot rellena el honeypot, recibe la respuesta normal sin que se haga nada.

### 2.3 Verificación (`/verify`)

1. El email enlaza a `/verify?token=…`. Abrir el enlace **no verifica nada**: la página hace un `POST` (para que los escáneres de enlaces de los clientes de correo no lo consuman).
2. `POST /api/auth/verify/preview` muestra el username y el email del registro.
3. El usuario **vuelve a escribir su contraseña** (`POST /api/auth/verify`). Así se demuestra que es quien se registró y no solo alguien que lee ese buzón.
4. Cada intento consume uno de los **5 permitidos** en una única sentencia `UPDATE` atómica (los intentos simultáneos no se saltan el límite). Al quinto fallo se borra el registro pendiente y hay que registrarse de nuevo.
5. Si es correcta, en una transacción se consume el enlace, se comprueba que nadie haya cogido el username o el email entretanto y se crea el `User` con rango BASIC.
6. Se inicia sesión directamente (buzón y contraseña ya demostrados) y, si el usuario lo marca, se recuerda el dispositivo.

Si el enlace ha caducado, la página ofrece reenviarlo (`POST /api/auth/resend-verification`), lo que funciona mientras el registro pendiente siga guardado (24 h). Cada reenvío invalida el enlace anterior. El reenvío (desde el enlace caducado, desde "¿No te llegó el email de verificación?" en el login y desde "Revisa tu email") exige **Turnstile**, como el registro, con un token nuevo en cada intento. La respuesta es siempre la misma, `202 { status: "verification_sent", email }`, tanto si el email no existe como si ya tiene cuenta o tiene un registro pendiente, y solo este último recibe correo: la web dice "Si hay una cuenta pendiente de activar con ese email, te hemos enviado un enlace nuevo". El enlace nuevo se genera y se envía después de responder (`inBackground`), para que el tiempo de respuesta tampoco distinga los casos.

---

## 3. Inicio de sesión con código por email

Cada inicio de sesión desde un navegador que no es de confianza necesita **contraseña + código por email**.

### 3.1 Primer paso: contraseña (`POST /api/auth/login`)

- Se entra con **username o email** (`identifier`) y contraseña, y opcionalmente "Remember me".
- Si no existe la cuenta, se ejecuta igualmente argon2 contra un hash ficticio para que "no existe" y "contraseña incorrecta" tarden lo mismo. El error es siempre genérico: *"Incorrect username/email or password."*
- **Turnstile tras fallos**: después de **5 fallos en 15 minutos** sobre el mismo identificador (desde cualquier IP), el login exige además Turnstile. **No se bloquea la cuenta**, para que su dueño pueda seguir entrando, pero un bot repartido entre muchas IPs se frena. El contador va por identificador tal y como se escribe, exista o no la cuenta, para no revelar cuáles existen.
- Si la contraseña es correcta:
  - **dispositivo de confianza** → sesión iniciada directamente;
  - **cuenta con verificación en dos pasos** → no se envía email: se pide el código de la app (§3.8) y se responde `totp_required`;
  - si no → se genera un código, se envía por email y se responde `code_required` con el email enmascarado (`a***@dominio.com`).

### 3.2 El código

| Propiedad | Valor |
|---|---|
| Formato | **6 dígitos** (`000000`–`999999`), generados con `crypto.randomInt` |
| Validez | **10 minutos** |
| Intentos | **5 por código** y **10 por inicio de sesión** (contados también a través de los reenvíos, en Redis durante 1 h); al agotar cualquiera de los dos, el código se borra y hay que volver a escribir la contraseña. *"Te quedan N intentos"* muestra el menor de los dos |
| Almacenamiento | Nunca en claro: `HMAC-SHA256(CODE_SECRET, id + ":" + código)`. El id de la fila entra en el HMAC, así que un hash copiado a otra fila no sirve |
| Comparación | En tiempo constante (`timingSafeEqual`) |
| Vigencia | Solo vale el código más reciente; pedir otro invalida el anterior |
| Atado al navegador | Cookie `login_challenge` (HttpOnly, ruta `/api/auth/login`) con un token aleatorio cuyo hash se guarda con el código. El código solo funciona en el navegador que pasó el primer paso |
| Email | Asunto sin el código (para que no aparezca en la pantalla de bloqueo); el cuerpo indica el navegador que lo pidió |

Al escribirlo se ignoran los espacios (vale "123 456" pegado del email).

### 3.3 Segundo paso (`POST /api/auth/login/verify-code`)

- Cada intento consume uno de los 5 en un `UPDATE` atómico que solo tiene éxito mientras queden intentos; los intentos en paralelo no consiguen más de 5 entre todos.
- Si es correcto, se borra el código (comprobando también el hash, para que un código sustituido por un reenvío no valga) y se inicia sesión.
- Opciones:
  - **`remember`** (sesión larga): 30 días con cookie persistente; sin ella, cookie de sesión del navegador y caducidad en el servidor a las 24 h.
  - Si ese navegador ya tenía una sesión (de otra cuenta o de la misma), se borra al iniciar la nueva, en cualquier forma de entrar (contraseña, Google/Discord, verificación del registro).
  - **`rememberDevice`**: el navegador pasa a ser de confianza durante 30 días.

### 3.4 Reenviar el código (`POST /api/auth/login/resend-code`)

Mantiene el mismo *challenge*, genera un código nuevo con sus propios 5 intentos y reinicia los 10 minutos. No da intentos nuevos al inicio de sesión: los 10 en total siguen contando.

### 3.5 Dispositivos de confianza

- Cookie `trusted_device` (HttpOnly, ruta `/api/auth`) con un token aleatorio de 32 bytes; en la base de datos solo va su SHA-256.
- Validez de **30 días**. Permite **saltarse el código, nunca la contraseña**.
- La cookie de otro usuario en el mismo navegador no cuenta.
- En **Settings** se ven y se revocan uno a uno o todos (`GET/DELETE /api/auth/devices`).

### 3.6 Inicio de sesión con Google o Discord

Los paneles **Log in** y **Register** tienen los botones **"Continue with Google"** y **"Continue with Discord"** sobre el formulario, separados por un "or". Usan el flujo OAuth 2.0 *authorization code*, implementado con `fetch` y sin librerías (`src/auth/oauth.js`). El login con email y contraseña no cambia.

1. **`GET /api/auth/google` o `/api/auth/discord`**: genera un `state` aleatorio de 32 bytes y un `code_verifier` PKCE (otros 32 bytes, nuevo en cada intento), los guarda en la cookie `oauth_state` (HttpOnly, SameSite=Lax, ruta `/api/auth`, 10 min) junto con el "Keep me logged in" del formulario y la página a la que volver (solo rutas del propio sitio, para que no sirva de redirección abierta), y redirige al proveedor con el `code_challenge` (SHA-256 del verificador, `code_challenge_method=S256`). Los scopes son `openid email profile` en Google y `identify email` en Discord.
2. **`GET /api/auth/<proveedor>/callback`**:
   - la cookie se borra siempre, al primer uso;
   - el `state` de la URL tiene que coincidir con el de la cookie (comparación en tiempo constante). Así solo vale en el navegador que pulsó el botón, lo que impide el *login CSRF*;
   - sin `code_verifier` en la cookie se falla con el error genérico (`failed`) sin llamar al proveedor;
   - se cambia el `code` por un token de acceso, enviando el `code_verifier` (si no corresponde al `code_challenge`, el proveedor lo rechaza y se falla con el error genérico), y se lee el perfil (id, email, si el proveedor lo ha verificado y nombre). El token se usa una sola vez y no se guarda.
3. Según el perfil:
   - **ya hay un `OAuthAccount`** con ese proveedor e id → se inicia sesión con su usuario. Va por el id, así que sigue funcionando aunque el email cambie en el proveedor;
   - **hay un usuario con el mismo email y el proveedor lo da por verificado** (`email_verified` en Google, `verified` en Discord), y la cuenta no tiene ya otra cuenta de ese proveedor → **no se vincula todavía**. Se envía al email de la cuenta un **código de 6 dígitos** (`EmailCode` con `purpose` `OAUTH_LINK`, 10 min, 5 intentos, de un solo uso, atado a la cookie por `challengeHash`), los datos del proveedor esperan **15 minutos** (Redis, guardados hasta 1 hora solo para poder decir que caducó) detrás de la cookie `oauth_link` (HttpOnly, SameSite=Lax, ruta `/api/auth/oauth`) y el navegador va a **`/link-account`**: *"You already have an account with this email"*, con el campo del código, **"Resend code"** y **"Cancel, don't link"**. Solo con el código correcto (`POST /api/auth/oauth/link/confirm`) se crea el `OAuthAccount`, se envía el aviso **"Google/Discord was linked to your Showdown Planner account"** y se inicia sesión. Si se cancela (`POST /api/auth/oauth/link/cancel`) o caduca, no se vincula nada. Reenviar (`POST /api/auth/oauth/link/resend`) invalida el código anterior; como mucho 1 por minuto y 5 por hora por cuenta, contando el del callback. Así una cuenta de Google o Discord con el mismo email, o un proveedor que se equivoque al verificarlo, no puede apoderarse de la cuenta. Las cuentas nuevas creadas con Google o Discord no reciben el aviso;
   - **el email no está verificado** → no se vincula ni se crea nada, y se vuelve al login con un aviso;
   - **no hay ningún usuario** → el perfil se guarda **10 minutos** en Upstash Redis detrás de un token aleatorio en la cookie `oauth_signup` (ruta `/api/auth/oauth`), y el navegador va a **`/signup/username`**. Esa página pide el username y la casilla "I'm 14 or older", con las mismas reglas que el registro; el username tampoco puede estar reservado por un registro pendiente. `POST /api/auth/oauth/signup` crea en una transacción el `User` (rol BASIC, **sin contraseña**) y el `OAuthAccount`, y entonces inicia sesión. Como en el registro normal, se rechazan los emails desechables.
4. **Sin código por email** para entrar en una cuenta ya vinculada o crear una nueva: el proveedor ya ha comprobado quién es, igual que el enlace de verificación en el registro. La sesión es **la misma que con contraseña** (`startSession`, con o sin "Keep me logged in") y no marca el dispositivo como de confianza.
5. **Mismas reglas que el login normal**:
   - el límite de **10 logins fallidos cada 15 min por IP** es un único contador para la contraseña, los callbacks, el paso del username y los códigos erróneos de `/link-account`;
   - solo pueden entrar las cuentas no borradas, porque no hay baneo de cuenta: una restricción del foro solo deja fuera del foro (Especificación §33), se entre como se entre.
6. **Errores**: si el usuario cancela en el proveedor, el `state` no cuadra, el proveedor falla, se supera el límite o el email no sirve, el navegador vuelve a `/login?oauth_error=<motivo>` y la página lo explica en palabras. Nunca acaba en una página en blanco ni en un JSON.
7. **Redirect URI**: `PUBLIC_URL` + `/api/auth/<proveedor>/callback`, o el primer `CLIENT_ORIGIN` si `PUBLIC_URL` está vacía. En local pasa por el proxy de Vite (puerto 5173), de modo que las cookies quedan en el mismo origen que la web.

### 3.7 Cuentas conectadas (Settings)

El apartado **Connected accounts** de Settings tiene una fila por proveedor con su logo, si está vinculado y, en ese caso, el email de esa cuenta del proveedor. Es el último que nos dio, guardado en `OAuthAccount.email` solo para mostrarlo; nunca sirve para entrar. Lo devuelve `GET /api/auth/oauth/accounts`.

**Vincular** ("Link") sirve con cualquier email, no solo con el de la cuenta, y no pide código: ya hay sesión iniciada. La vinculación por email verificado al entrar (§3.6) sí pide el código enviado a la cuenta.

- Usa las mismas rutas y redirect URIs que el login: `GET /api/auth/<proveedor>?intent=link`, que solo funciona con la sesión iniciada (sin ella vuelve al login). El `state` de la cookie lleva además el modo y el id del usuario de la sesión.
- En el callback se comprueba, además del `state`, que el navegador sigue con la sesión de **ese mismo usuario**. Si ha cerrado sesión o ha entrado otra cuenta entretanto, no se vincula nada.
- El resultado se muestra siempre de vuelta en Settings (`/profile/settings?oauth=<resultado>`). En este modo **nunca** se inicia sesión ni se crean usuarios:
  - ya vinculada a este usuario → nada que hacer, con un aviso;
  - vinculada a **otro** usuario → no se mueve: *"This Google account is already linked to another Showdown Planner account."*;
  - el usuario ya tiene **otra** cuenta de ese proveedor → error. Como máximo una por proveedor, garantizado también en la base de datos (`@@unique([userId, provider])`). Lo mismo al entrar: una segunda cuenta del mismo proveedor con el email verificado de la cuenta no se vincula;
  - si no → se crea el `OAuthAccount` y se envía el aviso de cuenta vinculada.
- Mismo límite de fallos que el resto de OAuth y el mismo `state` de un solo uso. Un `state` de otro navegador o de otro usuario no sirve.

**Desvincular** ("Unlink"):

- `POST /api/auth/oauth/unlink/request` envía un **código de 6 dígitos** (10 min, 5 intentos) y `POST /api/auth/oauth/unlink/confirm` lo comprueba y desvincula.
- El id del código empieza por el proveedor y forma parte de su HMAC, así que un código pedido para Google no desvincula Discord.
- **Nunca deja la cuenta sin forma de entrar**: si la cuenta no tiene contraseña y es su único proveedor, se rechaza, también al confirmar por si algo cambió entretanto. Settings desactiva el botón y explica que antes hay que poner una contraseña o vincular otro proveedor.
- Al terminar se envía el aviso **"Google/Discord was unlinked from your Showdown Planner account"**.

**Cuentas sin contraseña.** Las creadas con Google o Discord no tienen contraseña (`passwordHash` nulo):

- si se intenta el login normal con ellas, la respuesta es **exactamente la de un usuario o contraseña incorrectos** (401 `INVALID_CREDENTIALS`, mismo contador de fallos y Turnstile, argon2 sobre el hash ficticio como cuando no hay cuenta), así que no revela qué cuentas son de Google o Discord. Solo el registro de seguridad lo distingue (`LOGIN_FAILED` con `reason: OAUTH_ONLY`). Para orientar al dueño, el formulario de login muestra a todo el mundo un aviso fijo: *"Signed up with Google or Discord? Use those buttons above, or set a password with "Forgot your password?"."*;
- "Olvidé mi contraseña" y el cambio de contraseña desde Settings sirven también para ponerla por primera vez (§4);
- el cambio de email y el borrado de cuenta piden un código por email en lugar de la contraseña (§5, §6).

### 3.8 Verificación en dos pasos (app de autenticación)

En desarrollo: el login ya la exige a las cuentas que la tienen activa; activarla desde Settings, Google/Discord y la recuperación sin códigos llegan en los bloques siguientes. Es opcional: TOTP (RFC 6238: 6 dígitos, pasos de 30 s, se acepta el paso anterior y el siguiente) con una app de autenticación, más **10 códigos de recuperación** de un solo uso (`xxxx-xxxx-xx`).

- **Primer paso** (`POST /api/auth/login`): con la contraseña correcta y sin un dispositivo de confianza **de esa cuenta**, se crea un `TwoFactorChallenge` (`method: PASSWORD`, el "Remember me" del formulario, 10 minutos) atado a la cookie `login_challenge` (la misma del código por email, guardada como SHA-256) y se responde `{ status: 'totp_required' }`. **No se envía ningún email**: con la 2FA activa, el código por email no sustituye a la app. Si falta `TOTP_ENCRYPTION_KEY`, la respuesta es **503 `TWO_FACTOR_UNAVAILABLE`**, nunca el código por email (sería rebajar la seguridad). Un dispositivo de confianza sigue saltándose el paso durante 30 días.
- **Código de la app** (`POST /api/auth/login/verify-totp`, `{ code, rememberDevice }`): se descifra el secreto (AES-256-GCM, §9.2) y se comprueba la ventana sin los pasos ya usados. El paso aceptado se guarda en `User.totpLastStep` con un `UPDATE` atómico que solo tiene éxito si es posterior al último (`totpLastStep IS NULL OR totpLastStep < paso`): **un mismo código entra una sola vez**, aunque llegue dos veces a la vez o en otro challenge.
- **Código de recuperación** (`POST /api/auth/login/verify-recovery`, `{ code, rememberDevice }`): se aceptan mayúsculas o minúsculas, espacios y guiones. Se calcula su HMAC y se **borra** (`deleteMany` por `userId` y hash): solo es un acierto si borra exactamente uno, así que dos peticiones con el mismo código no entran las dos. La respuesta incluye `remaining` (los que quedan), se envía el aviso **"A recovery code was used on your Showdown Planner account"** con el navegador, la hora (UTC) y cuántos quedan, y se registra `RECOVERY_CODE_USED` (`metadata.remaining`). La web lo muestra antes de seguir: *"You have N recovery codes left."*, y con 2 o menos sugiere generar otros en Settings.
- En los dos casos, al acertar se borra el challenge (en la misma transacción que gasta el código o el paso), se inicia sesión con el "Remember me" del primer paso, el navegador pasa a ser de confianza si se pidió (`rememberDevice`) y se registra `LOGIN_SUCCEEDED` con `secondStep: 'totp'` o `'recovery_code'`.
- **Fallos**: cada intento (de la app o de recuperación, juntos) consume uno de los **5 del challenge** en un `UPDATE` atómico, antes de comprobar el código. Un código mal formado (no son 6 dígitos, o no puede ser de recuperación) da 400 en el campo sin gastar intento. Un fallo responde 401 `TWO_FACTOR_CODE_WRONG` con `attemptsLeft` y registra `TWO_FACTOR_CODE_FAILED` (`method: totp | recovery`, `attemptsLeft`), que cuenta en los avisos del registro de seguridad. Al quinto, el challenge se borra, se registra `LOGIN_LOCKED` (`reason: TWO_FACTOR_ATTEMPTS`) y se responde 400 `TWO_FACTOR_ATTEMPTS`: hay que volver a escribir la contraseña. Un challenge caducado, inventado o de la otra clase (el del código por email) da 400 `TWO_FACTOR_EXPIRED`, y lo mismo si la 2FA se desactivó mientras tanto.
- **Límites**: además de los 5 por challenge, el límite por IP de los códigos de login (10 / 15 min, compartido con `verify-code`) y **10 fallos / 15 min por cuenta**, sumando todos sus challenges y las dos clases de código (429 `TWO_FACTOR_RATE_LIMITED`, que frena incluso el código correcto hasta que pasa la ventana). Sin este último, quien sepa la contraseña podría abrir challenges sin fin, porque ninguno envía un email que lo frene.
- **Lo que nunca se guarda**: ni el secreto ni los códigos van a los metadatos del registro (sus claves nunca contienen `code`) ni a los logs, que además enmascaran cualquier `xxxx-xxxx-xx`.

---

## 4. Contraseñas

### 4.1 Olvidé mi contraseña

1. `POST /api/auth/password/forgot` con el email y **Turnstile**.
2. Si hay cuenta → enlace de restablecimiento de **15 minutos y un solo uso** (el anterior deja de valer). Si solo hay un registro pendiente sin verificar → se reenvía el enlace de verificación. Si no hay nada → no se envía nada.
3. La respuesta es siempre **202 `reset_sent`**, exista o no la cuenta.
4. `/reset-password?token=…` → `POST /api/auth/password/reset` con la nueva contraseña (mismas reglas que en el registro).
5. En una transacción: se cambia el hash y se cierran **todas las sesiones**, se borran **todos los dispositivos de confianza**, códigos y enlaces pendientes y cualquier cambio de email en curso.
6. Se envía el aviso **"Your password has changed"** y el usuario vuelve al login, que pedirá código porque todos los dispositivos se han revocado.

### 4.2 Cambio de contraseña con sesión iniciada

1. `POST /api/auth/password/change/request` con la **contraseña actual** → se envía un **código de 6 dígitos** (10 min, 5 intentos). Llamarlo otra vez equivale a reenviar. Una cuenta sin contraseña (Google o Discord) no manda ninguna: le basta el código para poner la primera, porque la sesión y el buzón sustituyen a la contraseña. "Olvidé mi contraseña" (§4.1) también sirve para eso.
2. `POST /api/auth/password/change/confirm` con el código y la nueva contraseña. La nueva contraseña se valida antes de gastar un intento del código.
3. En una transacción: se cambia el hash, se cierran **las demás sesiones** (la actual se mantiene), se revocan los demás dispositivos de confianza y se cancelan enlaces de restablecimiento y cambios de email pendientes.
4. Aviso por email de que la contraseña ha cambiado.

---

## 5. Cambio de email

1. `POST /api/auth/email/change/request` con la nueva dirección y la **contraseña actual**. Una cuenta sin contraseña manda primero solo la nueva dirección, lo que envía un **código de 6 dígitos a la dirección actual** (10 min, 5 intentos), y repite la petición con ese código.
2. Se envía un **enlace de 15 minutos y un solo uso a la nueva dirección**, y un aviso a la actual de que se ha pedido el cambio.
3. El email **solo cambia al confirmar** desde `/confirm-email` (con un `POST`, nunca solo por abrir el enlace).
   - Si se confirma en el navegador donde hay sesión, esa sesión y ese dispositivo se mantienen; si no, se cierran todas las sesiones y se revocan todos los dispositivos.
   - Se anulan los códigos y enlaces enviados a la dirección antigua.
4. La dirección antigua recibe **"Your email has changed"** con un enlace **"deshacer" válido 7 días** (`/undo-email`). Usarlo devuelve la cuenta a esa dirección, cierra todas las sesiones, revoca los dispositivos, desvincula las cuentas de Google o Discord vinculadas desde el cambio (pudieron entrar por la dirección que se deshace) y lleva a elegir una contraseña nueva. En una cadena de cambios, la dirección original conserva la última palabra.

---

## 6. Borrado de cuenta

Desde **Settings**: contraseña actual (solo si la cuenta tiene) → **código de 6 dígitos** por email (10 min, 5 intentos) → confirmación. Se borran los equipos, sesiones, dispositivos, propuestas pendientes, las cuentas de Google o Discord vinculadas y todos los tokens. La fila del usuario se conserva como **"Deleted user"**, sin email ni contraseña, para que sus mensajes del foro no dejen huecos en los hilos. Se envía un aviso final de cuenta borrada.

---

## 7. Rate limiting y límites

Los contadores viven en **Upstash Redis** (vía `REDIS_URL`), compartidos por todas las instancias de Vercel. Si Redis falla, las peticiones **se dejan pasar** (`passOnStoreError`) en vez de tumbar la API. Al superar un límite, la API responde **429** con *"Too many attempts. Please wait a few minutes and try again."* y las cabeceras estándar `RateLimit` (draft-8).

### 7.1 Autenticación

| Acción | Límite | Clave |
|---|---|---|
| Login fallido (contraseña, callbacks de Google/Discord, también al vincular, y elección de username, un solo contador) | 10 / 15 min (solo cuentan los fallos) | IP |
| Login: Turnstile obligatorio | Desde 5 fallos / 15 min | Identificador escrito |
| Códigos de login enviados | 5 / 15 min | Cuenta |
| Comprobar código de login | 10 / 15 min (además de 5 por código y 10 por inicio de sesión) | IP |
| Verificación en dos pasos: código de la app o de recuperación | 10 / 15 min por IP (el mismo contador que el código de login) · 5 por challenge · 10 fallos / 15 min por cuenta, sumando challenges (solo cuentan los fallos) | IP · Cuenta |
| Reenviar código de login | 1 / min y 5 / hora | Usuario |
| Registro | 5 / hora | IP |
| Verificar registro (preview + verify) | 20 / 15 min | IP |
| Reenviar verificación | 10 / hora (más Turnstile) y 3 emails / hora por dirección, en silencio | IP · email |
| Olvidé mi contraseña | 10 / hora | IP |
| Restablecer contraseña | 20 / 15 min | IP |
| Cambio de contraseña: contraseña actual errónea | 5 / 15 min | Usuario |
| Cambio de contraseña: códigos enviados | 1 / min y 5 / hora | Usuario |
| Cambio de contraseña: confirmar | 10 / 15 min | Usuario |
| Cambio de email: contraseña errónea / peticiones | 5 / 15 min · 10 / hora | Usuario |
| Cambio de email: preview + confirm | 20 / 15 min | IP |
| Deshacer cambio de email | 20 / 15 min | IP |
| Borrado de cuenta | 5 fallos / 15 min · códigos 1 / min y 5 / hora · confirmar 10 / 15 min | Usuario |
| Desvincular Google / Discord | Códigos 1 / min y 5 / hora · confirmar 10 / 15 min | Usuario |
| Vincular Google / Discord por email (`/link-account`) | Códigos 1 / min y 5 / hora (el del callback incluido) · 5 intentos por código · los fallos cuentan en el límite de login | Cuenta · IP |

### 7.1b Resto de la API

Mismo mecanismo (`limiter()` en `backend/src/lib/limits.js`): Redis, `no-store` en el 429 y un evento `RATE_LIMITED` en el registro de seguridad por clave y ventana.

| Acción | Límite | Clave |
|---|---|---|
| Guardar equipos: crear, editar y restaurar una versión (`POST /teams`, `PATCH /teams/:id`, `POST /teams/:id/versions`), un solo contador | 30 / min y 300 / hora; responde `TEAM_SAVE_RATE_LIMITED` (*"Estás guardando equipos muy deprisa…"*) | Usuario |
| Buscar en el foro (`GET /forum/topics?q=`) | 60 / min; sin `q` no cuenta | IP |
| Perfil público (`GET /users/:username`) | 60 / min | IP |
| Galería pública (`GET /teams/public`) | 120 / min; el equipo del día (`/teams/featured`) no tiene límite porque lo sirve la CDN | IP |
| Foro: respuestas · temas · me gusta · reportes · apelaciones | 6 / min · 10 / hora · 60 / min · 20 / hora · 5 / hora | Usuario |
| Tiradas shiny (Create y Generate Team) | 20 / min y 300 / día | Usuario, o IP sin sesión |
| Generate Team | 30 / min, y uno a la vez | IP · usuario |
| Importar equipo | 20 / min y 200 / hora | IP |
| Catálogo de Pokémon · configuración de formatos · validar equipo | 120 / min cada uno | IP |
| Imagen de un equipo | 30 / min | IP |
| Trainer card | 60 / min | IP |
| Propuestas de sets (colaboradores) | 30 / hora | IP |

Las versiones de un equipo no tienen tope ni se borran: la página de comparar da por hecho que existen todas de la 1 a la última, la página del equipo muestra "versión X de N" y los enlaces con `?version=N` dejarían de funcionar. Solo se crea una versión cuando cambian los Pokémon o sus sets, o al restaurar una, y el límite de guardado frena el abuso.

### 7.2 Límites de envío de email

| Límite | Valor | Notas |
|---|---|---|
| Por destinatario | **3 emails / hora** a la misma dirección | No aplica a los códigos pedidos por un usuario ya identificado (login, cambio de contraseña, borrado, desvincular, vincular por email), que tienen sus propios límites por usuario, ni a los avisos de seguridad tras un cambio autenticado o al vincular o desvincular Google/Discord |
| Tope diario propio | `MAIL_DAILY_LIMIT` (380 por defecto), por fecha UTC | Por debajo de la cuota gratuita del proveedor |
| Reserva para emails críticos | Los emails de registro (prioridad *normal*) se cortan al **75 %** del tope diario | Así siempre queda margen para códigos de login, contraseñas y avisos de seguridad (prioridad *alta*) |

Si se alcanza el tope diario, los formularios públicos responden igual que siempre; solo los códigos que el usuario está esperando devuelven **503** *"We can't send you the code right now"*.

### 7.3 Bloqueos

- **No hay bloqueo de cuenta por contraseña**: tras 5 fallos se exige Turnstile, y el límite por IP frena los ataques desde una sola máquina.
- **Códigos**: al quinto intento erróneo el código se destruye y hay que pedir otro (y, en el login, volver a poner la contraseña).
- **Registro pendiente**: al quinto intento erróneo de contraseña en `/verify` se borra.
- **Turnstile** falla cerrado en producción: si falta la clave o Cloudflare no responde, la acción devuelve 503 en vez de saltarse la comprobación.

---

## 8. Envío con Brevo

- El backend envía por **SMTP con nodemailer**. El proveedor principal es **Brevo** (`SMTP_URL`) y hay un **proveedor de respaldo opcional** (`SMTP_URL_FALLBACK`) que se prueba una vez si el principal falla. Cambiar de proveedor es solo configuración.
- **Remitente**: una dirección *no-reply* del dominio **showdownplanner.com** (`MAIL_FROM`). El dominio está autenticado en el proveedor con **SPF y DKIM** (y DMARC recomendado), con los registros DNS en Cloudflare.
- **Envío en segundo plano**: la petición no espera al proveedor. En Vercel se usa `waitUntil` (`@vercel/functions`) para que la función no se congele antes de que salga el email. Así el tiempo de respuesta no revela si se ha enviado un email.
- Los errores de envío se registran en los logs, sin mostrarlos al usuario ni incluir códigos o enlaces.
- En producción, si falta `SMTP_URL`, el email **no se envía** y solo se registra el asunto (nunca se escriben códigos ni enlaces en los logs).
- Los enlaces de los emails se construyen con `PUBLIC_URL` (https obligatorio en producción) y llevan el idioma del correo delante (`/es/verify?token=…`, `/en/reset-password?token=…`). Los enlaces de correos enviados antes, sin idioma, siguen funcionando: el servidor los redirige (302, con el token en la query) al idioma del visitante.

### Plantillas

Los asuntos de la tabla son los ingleses; cada plantilla tiene su versión en español, con los mismos datos.

| Email (asunto) | Contenido | Prioridad |
|---|---|---|
| Confirm your Showdown Planner account | Enlace de registro (15 min) | Normal |
| You already have a Showdown Planner account | Registro con un email que ya tiene cuenta; botón a "olvidé mi contraseña" | Normal |
| Your Showdown Planner login code | Código de inicio de sesión (10 min) y el navegador que lo pidió | Alta |
| Reset your Showdown Planner password | Enlace de restablecimiento (15 min, un solo uso). En una cuenta sin contraseña añade que entra con Google/Discord y que no necesita contraseña para seguir usándola | Alta |
| Your code to change your Showdown Planner password | Código de cambio de contraseña (10 min) | Alta |
| Your Showdown Planner password has changed | Aviso, con botón para restablecerla si no fue el usuario | Alta |
| Confirm your new Showdown Planner email | A la nueva dirección: enlace de confirmación (15 min, un solo uso) | Alta |
| A change of email was requested on your Showdown Planner account | A la dirección actual: aviso del cambio pedido, con botón para restablecer la contraseña | Alta |
| Your Showdown Planner email has changed | A la dirección antigua: aviso con el enlace para deshacer (7 días) | Alta |
| Your former Showdown Planner account changed its email again | A una dirección que aún guarda un enlace para deshacer, si el email vuelve a cambiar: le recuerda que ese enlace sigue valiendo | Alta |
| Your code to delete your Showdown Planner account | Código de borrado de cuenta (10 min) | Alta |
| Your code to change your Showdown Planner email | Cuenta sin contraseña: código a la dirección actual antes de cambiar el email (10 min) | Alta |
| Google / Discord was linked to your Showdown Planner account | Al vincular una cuenta de Google o Discord a una cuenta que ya existía, por email verificado al entrar o desde Settings (no al crear una cuenta nueva con ellos): qué proveedor y cuándo (fecha y hora en UTC), con botón para cambiar la contraseña (o ponerla, vía "olvidé mi contraseña") y la indicación de escribir a contact@showdownplanner.com para desvincularla si no fue el usuario | Alta |
| Your code to link Google / Discord to your Showdown Planner account | Al entrar con Google o Discord cuyo email verificado ya tiene cuenta: código para confirmar la vinculación en `/link-account` (10 min) | Alta |
| Your code to unlink Google / Discord from your Showdown Planner account | Código para desvincular ese proveedor desde Settings (10 min) | Alta |
| Google / Discord was unlinked from your Showdown Planner account | Aviso tras desvincular: qué proveedor y cuándo (UTC), con botón para cambiar la contraseña y la dirección de contacto si no fue el usuario | Alta |
| Your Showdown Planner account has been deleted | Aviso final de cuenta borrada | Alta |
| A recovery code was used on your Showdown Planner account | Tras entrar con un código de recuperación de la verificación en dos pasos: navegador, fecha y hora (UTC) y cuántos códigos quedan (sin el código), con botón para cambiar la contraseña si no fue el usuario | Alta |

### Diseño de los correos

Los 16 correos se construyen con **una única plantilla común**, que genera a la vez el HTML y el texto plano a partir de las mismas piezas (título, párrafos, código, botón y aviso). Así todos comparten diseño y ningún correo sale sin su versión en texto plano.

- **Idiomas**: los textos están en los mismos archivos de idioma que la web (`shared/locales/<idioma>.json`, sección `emails`; el frontend la deja fuera de lo que descarga el navegador). Cada plantilla recibe el idioma; uno que la web no tenga, o un texto que falte, sale en inglés. El `<html lang>` del correo, las comillas del texto plano y la descripción del navegador del código de inicio de sesión ("Firefox en Windows") siguen el idioma, y la fecha de los avisos de vinculación se escribe con `Intl` en ese idioma, siempre en UTC ("4 December 2026, 11:45 UTC" / "4 de diciembre de 2026, 11:45 UTC").

- **HTML apto para clientes de correo**: maquetación con tablas, todos los estilos en línea, ancho máximo de **560 px** centrado, sin CSS externo, imágenes, SVG ni JavaScript. Para Outlook de escritorio hay un ancho fijo y un ajuste de fuente dentro de comentarios condicionales que solo lee Outlook.
- **Colores de la web** (tema claro de la paleta compartida): fondo Merino `#F5EEDD`, tarjeta blanca, cabecera y acentos en Venice Blue `#16587B` y detalles (bordes y franja bajo la cabecera) en Rock Blue `#84B3CE`.
- **Tipografía**: Geist con respaldo Helvetica/Arial y, para el código, Geist Mono con respaldo monoespaciado. Las fuentes web casi no funcionan en correo, así que la mayoría de clientes muestran el respaldo.
- **Cabecera** con "Showdown Planner" en texto, sin imágenes.
- **Código** de 6 dígitos grande, en monoespaciada, con separación entre letras y dentro de una caja de fondo suave, para leerlo y copiarlo con facilidad. Debajo, cuándo caduca (**10 minutos**, el mismo valor que usa el backend; un test comprueba que coinciden).
- **Botón** para los enlaces, con la dirección completa escrita debajo para los clientes que no muestran botones.
- **Aviso** "If this wasn't you…" en un recuadro aparte y **pie** con el enlace a https://showdownplanner.com y la dirección de contacto contact@showdownplanner.com (también en el texto plano).
- **Preheader** oculto con el motivo del correo, que la bandeja muestra junto al asunto. Ni el asunto ni el preheader llevan el código, para que no aparezca en la pantalla de bloqueo.
- **Modo oscuro**: cada celda declara su propio color de fondo, así que un cliente en modo oscuro nunca deja texto oscuro sobre un fondo transparente.
- Todo lo que escribe el usuario (username, emails) se escapa antes de entrar en el HTML.

Los correos se pueden revisar sin enviárselos a nadie: un script genera los HTML en archivos locales para abrirlos en el navegador, y otro manda las 16 plantillas a un buzón de pruebas local (Mailpit) con un transporte propio que solo acepta `localhost`. Los dos lo hacen en todos los idiomas de la web (32 correos con inglés y español).

---

## 9. Medidas de seguridad

### 9.1 Contraseñas

- **argon2id** con los parámetros recomendados por OWASP (19 MiB de memoria, 2 iteraciones, paralelismo 1), en formato PHC con sal incluida.
- Hash ficticio cuando la cuenta no existe, para igualar tiempos.
- Tras una contraseña correcta, si el hash se hizo con parámetros más bajos que los actuales (`argon2.needsRehash`), se vuelve a calcular en segundo plano; así se pueden subir los parámetros sin forzar a nadie a cambiar la contraseña.
- El hash se calcula también cuando el registro es con un email existente, para que el tiempo de respuesta no lo delate.

### 9.2 Tokens y códigos

| Elemento | Generación | Se guarda |
|---|---|---|
| Sesión, dispositivo de confianza, enlaces de email, challenge de login | 32 bytes aleatorios (base64url) | Solo **SHA-256** |
| Código de 6 dígitos | `crypto.randomInt` | **HMAC-SHA256** con `CODE_SECRET` y el id de la fila |
| Ticket de tirada shiny | Firmado con HMAC (propósito separado) | Id del ticket usado, hasta que caduque |

Si se filtrara la base de datos, no daría sesiones ni enlaces válidos. Cambiar `CODE_SECRET` invalida los códigos pendientes y los tickets shiny, pero no afecta a sesiones, contraseñas ni equipos guardados.

### 9.3 Sesiones y cookies

| Cookie (producción) | Atributos | Duración |
|---|---|---|
| `__Host-sp_session` | HttpOnly, Secure, SameSite=Lax, Path=/ | 30 días con "Remember me"; si no, hasta cerrar el navegador (24 h máx. en el servidor) |
| `__Secure-trusted_device` | HttpOnly, Secure, SameSite=Lax, Path=/api/auth | 30 días |
| `__Secure-login_challenge` | HttpOnly, Secure, SameSite=Lax, Path=/api/auth/login | 10 min |
| `__Secure-oauth_state` | HttpOnly, Secure, SameSite=Lax, Path=/api/auth | 10 min (se borra al volver del proveedor) |
| `__Secure-oauth_signup` | HttpOnly, Secure, SameSite=Lax, Path=/api/auth/oauth | 10 min |
| `__Secure-oauth_link` | HttpOnly, Secure, SameSite=Lax, Path=/api/auth/oauth | 1 h (la vinculación deja de valer a los 15 min) |

- Sesiones de servidor en PostgreSQL; las caducadas se borran al leerlas y en la limpieza diaria.
- `lastUsedAt` se actualiza como mucho una vez por hora.
- En **Settings** se ven las sesiones abiertas y se pueden cerrar una a una o todas las demás. Los admins pueden cerrar todas las sesiones de un usuario.

### 9.4 Otras defensas

- **CSRF**: cookies `SameSite=Lax` y rechazo (403) de las peticiones que modifican datos desde un `Origin` no permitido. En Google/Discord, el `state` atado a la cookie impide el login CSRF.
- **Google/Discord**: PKCE (S256) en los dos; solo se vincula por email si el proveedor lo ha verificado **y** el dueño de la cuenta escribe el código que se le envía; `next` solo acepta rutas del propio sitio.
- **Caché**: todas las respuestas de `/api/auth/*`, y las de cualquier ruta que dependa de la sesión, llevan `Cache-Control: no-store`, también los errores; ninguna puede quedar en una CDN o un proxy.
- **Cabeceras**: CSP estricta (sin `'unsafe-inline'`; de fuera solo Turnstile, las imágenes de PokéAPI y los dominios de Google Analytics 4, que solo se usan tras aceptar la analítica), `X-Frame-Options: DENY`, `nosniff` y `Referrer-Policy` en la web (`vercel.json`); `helmet` en la API. En todas partes (web, páginas de equipo, API y nginx en Docker), los mismos valores de `backend/src/lib/security-headers.js`: `Permissions-Policy` que apaga cámara, micrófono, geolocalización, pagos, USB, serie, HID, Bluetooth, MIDI, captura de pantalla, XR y Topics (sin tocar lo que puede pedir el iframe de Turnstile), `Cross-Origin-Opener-Policy: same-origin` (Google y Discord son redirecciones, no ventanas emergentes) y `Strict-Transport-Security: max-age=63072000; includeSubDomains`, sin `preload`. En Docker, HSTS lo pone Caddy y nginx no añade cabeceras a `/api`.
- **Validación** con Zod de todos los cuerpos, cuerpo JSON máximo de 20 kB y longitudes máximas en tokens y cookies.
- **Condiciones de carrera**: consumo de enlaces y códigos en transacciones o `UPDATE`/`DELETE` condicionados; intentos contados de forma atómica.
- **No enumeración de cuentas**: respuestas idénticas en registro, reenvío y "olvidé mi contraseña"; el contador de Turnstile no distingue cuentas existentes.
- **Arranque seguro**: en producción la API no arranca sin `CODE_SECRET` (32+ caracteres) o con orígenes que no sean `https://`.
- **Retención**: registros pendientes 24 h; códigos, enlaces, sesiones y dispositivos caducados se borran en la limpieza diaria (Vercel Cron).

### 9.5 Registro de seguridad

La tabla `SecurityEvent` guarda, con la IP, el navegador (máx. 200 caracteres) y unos pocos detalles en JSON:

- **Login**: correcto (con contraseña y código, con dispositivo de confianza, con Google o Discord, cuenta nueva incluida), contraseña errónea con el identificador intentado aunque la cuenta no exista (sin poder guardar una contraseña escrita por error: el nombre de usuario de la cuenta si existe; si no, lo escrito solo si es un email válido (una contraseña puede tener forma de nombre de usuario); si no, enmascarado a sus 2 primeros caracteres y su longitud, como `pi•••(13)`, con `identifierMasked`), código erróneo (del email, o de la app o de recuperación en la verificación en dos pasos, `TWO_FACTOR_CODE_FAILED`, que cuenta como fallo en los avisos), código de recuperación usado (`RECOVERY_CODE_USED`, con los que quedan), bloqueo (Turnstile exigido al llegar a 5 fallos, o código o challenge sin intentos) y la primera petición que frena cada límite de peticiones en su ventana (una por clave y ventana, no una por petición). Los fallos de Google o Discord se guardan con su motivo, salvo "Cancelar".
- **Cuenta**: vinculación de Google o Discord por email (pendiente, confirmada con el código, cancelada o caducada, y los códigos erróneos, que cuentan como fallos en los avisos) o desde Settings, y su desvinculación, cambio y restablecimiento de contraseña, cambio de email y su deshacer, cerrar sesión en los demás dispositivos, revocar los dispositivos de confianza y borrar la cuenta.
- **Equipo**: cambios de rango, cerrar las sesiones de otro usuario, restricciones y su levantamiento, apelaciones, denuncias resueltas, mensajes retirados y temas moderados de otros usuarios, y propuestas de sets decididas, con quién lo hizo, sobre quién y qué.

Nunca guarda contraseñas, códigos, tokens ni cookies: las claves de `metadata` que lo parezcan se descartan a cualquier profundidad. Se escribe después de responder (`inBackground`), así que no ralentiza ni rompe la petición: si falla, solo queda en el log de errores. Solo lo ven los ADMIN (panel → **Security log**, `GET /api/admin/security-events`, comprobado en el servidor), con filtros por tipo, usuario e IP y un aviso cuando una IP acumula 10 fallos de login, de código (del email o de la verificación en dos pasos) o de código de vinculación en la última hora, o una cuenta (o un identificador sin cuenta) 5. La limpieza diaria borra los eventos de más de **90 días**. La política de privacidad lo declara (fila "Registro de seguridad": interés legítimo, art. 6.1.f, 90 días).

---

## 10. Pendiente / próximas mejoras

No hay funciones de este flujo previstas y sin implementar en el código actual. Comportamientos que conviene tener presentes:

- **Sin bloqueo de cuenta** tras fallos de contraseña (decisión deliberada: Turnstile + límites por IP).
- El **proveedor SMTP de respaldo** está soportado en el código, pero es opcional: solo actúa si se configura `SMTP_URL_FALLBACK`.
