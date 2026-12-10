# Showdown Planner — Especificación completa

> Describe la aplicación tal y como está desplegada en producción en **https://showdownplanner.com**, a partir del código actual del repositorio. Lo que no está implementado aparece en [Pendiente / próximas mejoras](#13-pendiente--próximas-mejoras).

Documentos relacionados:

- `Showdown_Planner_Modalidades_Competitivas.md`: formatos, legalidad y recomendaciones de sets.
- `Showdown_Planner_Verificacion_Email.md`: registro, códigos por email, contraseñas y seguridad.

---

## 1. Descripción general

**Showdown Planner** es una aplicación web para planificar equipos competitivos de Pokémon pensados para jugarse en **Pokémon Showdown**. El usuario elige un formato (generación, reglamento, singles o dobles, metajuego y, si hace falta, regulación), monta el equipo con sets recomendados o hechos a mano, y la aplicación:

- valida el equipo con las mismas reglas que aplica el validador de Showdown;
- lo analiza (cobertura ofensiva, resistencias, debilidades, sinergia) y le da una **Team Score** de 0 a 100;
- lo exporta en el formato de texto del teambuilder de Showdown para pegarlo directamente allí.

Además incluye un generador automático de equipos, una galería de equipos públicos, un comparador, un foro con moderación y un panel de usuario con funciones según el rango.

**Objetivo:** que montar un equipo legal y equilibrado sea rápido y fácil de entender, sin salir del navegador, y que el resultado se pueda llevar a Showdown con un copiar y pegar.

La interfaz está en inglés. Es gratuita y no tiene pagos; las donaciones voluntarias (página Support) no desbloquean ninguna función.

---

## 2. Stack tecnológico

Versiones tomadas de los `package.json` y de los paquetes instalados.

### Frontend (`frontend/`)

| Tecnología | Versión | Uso |
|---|---|---|
| React / React DOM | 19.x (instalada 19.3.0) | Interfaz |
| React Router DOM | 7.x (instalada 7.18.4) | Rutas del lado del cliente |
| Vite | 7.x (instalada 7.3.6) | Servidor de desarrollo y build |
| @vitejs/plugin-react | 5.x | JSX / Fast Refresh |
| GSAP + @gsap/react | 3.15.1 / 2.1.2 | Animaciones (respetan `prefers-reduced-motion`) |
| i18next + react-i18next | 27.2.x / 18.0.x | Idiomas de la interfaz (inglés y español), con carga diferida de cada idioma |
| Vitest + Testing Library + jsdom | 5.1.x / 16.3.0 / 26.1.0 | Tests |
| CSS propio con tokens (sin framework CSS) | — | Estilos, tema claro y oscuro |

### Backend (`backend/`)

| Tecnología | Versión | Uso |
|---|---|---|
| Node.js | 24.x (`engines` en el `package.json` raíz) | Runtime |
| Express | 5.2.1 | API REST |
| Prisma ORM + @prisma/client | ~7.10.1 | Acceso a datos y migraciones |
| @prisma/adapter-pg + pg | 7.10.1 / 8.23.1 | Driver de PostgreSQL |
| Zod | 4.x | Validación de entradas |
| i18next | 27.2.x | Textos de los correos en el idioma de cada cuenta |
| argon2 | 0.45.1 | Hash de contraseñas (argon2id) |
| helmet | 8.3.0 | Cabeceras de seguridad de la API |
| cors / cookie-parser | 2.8.x / 1.4.x | CORS con credenciales, cookies |
| express-rate-limit + rate-limit-redis | 8.7.1 / 6.0.1 | Rate limiting |
| redis (cliente) | 6.3.0 | Contadores compartidos (Upstash Redis) |
| nodemailer | 10.1.7 | Envío de email por SMTP (Brevo) |
| @resvg/resvg-js | 2.6.x | Imagen PNG de equipos (tarjeta para compartir) |
| @vercel/functions | 3.11.1 | `waitUntil` para trabajo en segundo plano en Vercel |

### Código compartido (`shared/`)

Módulos ES que usan tanto el frontend como el backend: tabla de tipos, reglas de formato y validación de equipos y sets, análisis y Team Score, generador de equipos, exportación/importación en formato Showdown, formas (Megas, Primal, formas con objeto obligatorio), paleta de colores y los archivos de idioma (`shared/locales/en.json`, `es.json`).

### Infraestructura y servicios

| Servicio | Uso |
|---|---|
| **Vercel** | Aloja la web estática (`frontend/dist`) y la API como una única Vercel Function (`api/index.js`), región `fra1`. Cron diario de limpieza. |
| **Neon** | PostgreSQL gestionado. La app usa la conexión *pooled*; las migraciones de Prisma, la directa. |
| **Upstash Redis** | Contadores de rate limiting, límites de email y fallos de login, compartidos por todas las instancias serverless, el equipo del día (hasta la próxima 01:00 de Madrid) y los registros con Google o Discord que esperan su username (10 min). |
| **Brevo** | Proveedor SMTP principal para los emails transaccionales, enviados desde el dominio `showdownplanner.com`. Hay un proveedor de respaldo opcional por SMTP. |
| **Cloudflare** | DNS del dominio. **Cloudflare Turnstile** como verificación anti-bots. |
| **Google y Discord** | Inicio de sesión con OAuth 2.0 ("Continue with Google / Discord"), implementado con `fetch` y sin librerías. |
| **PokéAPI** | Datos generales de Pokémon (al importar) e imágenes, que se cargan en vivo desde `raw.githubusercontent.com` y nunca se guardan en el repositorio. |
| **Pokémon Showdown / Smogon (vía el proyecto pkmn)** | Formatos, banlists, tiers, learnsets, movimientos, objetos y habilidades (Showdown); sets recomendados y estadísticas de uso (Smogon). |

El repositorio también conserva una configuración alternativa con Docker Compose (PostgreSQL, Redis, API, nginx, Caddy con HTTPS automático y copias de seguridad diarias) para un servidor propio, pero producción corre en Vercel + Neon.

---

## 3. Arquitectura

```
Navegador ──HTTPS──► Vercel (showdownplanner.com)
                      ├─ /en/*, /es/*      → frontend/dist (SPA React: una copia de app.html por idioma y página pública)
                      ├─ /:lang/teams/:id  → Vercel Function: la página con la vista previa del equipo
                      ├─ sin idioma (/, /teams/:id, /verify…) → Vercel Function: 302 al idioma del visitante
                      └─ /api/*    → Vercel Function api/index.js → Express (backend/src/app.js)
                                         ├─► Neon PostgreSQL (Prisma + adapter pg)
                                         ├─► Upstash Redis (rate limits, contadores y equipo del día)
                                         ├─► Brevo SMTP (emails, en segundo plano con waitUntil)
                                         └─► Cloudflare Turnstile (siteverify)
Vercel Cron (03:00 UTC) ──► GET /api/cron/cleanup (con secreto)
```

- **Mismo dominio para web y API**: las cookies de sesión son de primera parte y `SameSite=Lax`.
- **Sin estado en la función**: todo lo que debe compartirse entre instancias (sesiones, códigos, contadores) vive en PostgreSQL o Redis.
- **El servidor nunca confía en el navegador**: cada equipo se valida y puntúa otra vez en el backend antes de guardarse.
- **Generate Team** se ejecuta en *worker threads* con cola limitada; si la cola está llena responde 503.
- **Modo mantenimiento** (`MAINTENANCE_MODE`): la API responde 503 en todo salvo `/api/health` y la web muestra la página de mantenimiento.

### Estructura de carpetas (resumida)

```
/
├── api/index.js              # Entrada de la Vercel Function: exporta la app de Express
├── vercel.json               # Build, rewrites, cabeceras (CSP), cron
├── backend/
│   ├── prisma/               # schema.prisma, migraciones, catálogo de formatos (seed)
│   ├── scripts/              # Importación de datos (PokéAPI, Showdown, Smogon), roles, foro…
│   ├── assets/fonts/         # Fuentes para generar la imagen PNG de los equipos
│   └── src/
│       ├── auth/             # Registro, login en dos pasos, Google/Discord, contraseñas, email, dispositivos, borrado
│       ├── teams/            # Equipos, versiones, shiny, equipo del día
│       ├── formats/          # Configuración de formatos y validación
│       ├── pokemon/          # Catálogo, sets, opciones de sets a mano, importación de texto
│       ├── generator/        # Generate Team en worker threads
│       ├── forum/ moderation/ contributions/ admin/ users/ share/ cron/
│       ├── middleware/       # Sesión, roles, origen (CSRF), mantenimiento, errores
│       └── lib/              # Mail, rate limits, Redis, contadores, Turnstile, limpieza…
├── frontend/
│   ├── public/               # favicon, og-image, theme.js
│   ├── scripts/tokens.js     # Genera los colores de tokens.css desde shared/palette.js
│   └── src/
│       ├── pages/            # Landing, Auth, Verify, Support, legales, mantenimiento…
│       ├── create/           # Create Team
│       ├── generate/         # Generate Team
│       ├── teams/            # Galería, página de equipo, análisis, comparador
│       ├── forum/            # Foro
│       ├── panel/            # Panel de usuario, moderación y administración
│       ├── components/ hooks/ lib/ animations/
│       └── styles/           # tokens.css, fonts.css, global.css, motion.css
├── scripts/                  # Lighthouse, sincronizar la documentación pública, gitleaks antes de cada commit (git-hooks/, check-secrets.js; `npm run hooks:install`)
├── .gitleaks.toml            # Reglas de gitleaks por defecto, con las excepciones de valores de test una a una
└── shared/                   # Reglas, análisis, generador y formato Showdown (front + back)
    └── locales/              # Un archivo de textos por idioma (en.json, es.json): web y correos
```

---

## 4. Modelo de datos

PostgreSQL gestionado con Prisma 7. Identificadores `cuid()` salvo donde se indica. Los tokens y códigos nunca se guardan en claro: solo su hash.

### 4.1 Cuentas y seguridad

| Modelo | Descripción | Relaciones |
|---|---|---|
| `User` | Cuenta: `username` (visible), `usernameKey` (minúsculas, único), `email` (único, minúsculas), `passwordHash` (argon2id; nulo en las cuentas que solo usan Google o Discord hasta que ponen una), `role`, `preferredLanguage` (idioma de la web y de los correos; `"en"` por defecto), `deletedAt` (cuenta borrada, se conserva anonimizada para el foro), `ageConfirmedAt` (casilla de 14 años o más). Verificación en dos pasos (en desarrollo): `totpSecret` (secreto TOTP cifrado con AES-256-GCM y `TOTP_ENCRYPTION_KEY`, formato `v1:iv:tag:ciphertext` con el id del usuario como dato asociado; nulo si está desactivada), `totpEnabledAt`, `totpLastStep` (último paso de 30 s aceptado: un código no vale dos veces), `totpPendingSecret` y `totpPendingAt` (activación sin confirmar, caduca a los 15 min). | 1:N con casi todo lo demás |
| `OAuthAccount` | Cuenta de Google o Discord que inicia sesión en un usuario: `provider` (enum `GOOGLE`, `DISCORD`), `providerAccountId` (el id del proveedor, que no cambia aunque cambie el email), `email` (opcional: el de esa cuenta del proveedor, solo para mostrarlo en Settings), `createdAt`. Único por (`provider`, `providerAccountId`) y por (`userId`, `provider`): como máximo una de cada proveedor por usuario. | N:1 `User` (cascade) |
| `Session` | Sesión de servidor: `tokenHash` (SHA-256), `expiresAt`, `lastUsedAt`, `userAgent`. | N:1 `User` (cascade) |
| `PendingRegistration` | Registro esperando el enlace del email; el `User` aún no existe. `tokenHash`, `expiresAt`, `verifyAttempts`, `language` (idioma del formulario: el del correo de verificación y el que tendrá la cuenta). | — |
| `EmailCode` | Código de 6 dígitos: `purpose` (`LOGIN`, `PASSWORD_CHANGE`, `ACCOUNT_DELETE`, `EMAIL_CHANGE` en cuentas sin contraseña, `OAUTH_UNLINK`, `OAUTH_LINK` para confirmar una vinculación por email), `codeHash` (HMAC), `challengeHash`, `attempts`, `expiresAt`. | N:1 `User` |
| `TrustedDevice` | Navegador que puede saltarse el código de login durante 30 días. | N:1 `User` |
| `RecoveryCode` | Código de recuperación de la verificación en dos pasos (10 por usuario, de un solo uso: se borra al usarlo). `codeHash` = HMAC-SHA256 con `CODE_SECRET`, el propósito y el id del usuario (único). | N:1 `User` (cascade) |
| `TwoFactorChallenge` | Segundo paso pendiente de un login con verificación en dos pasos, atado a la cookie `login_challenge` por `challengeHash`: `method` (enum `PASSWORD`, `GOOGLE`, `DISCORD`), `remember`, `next`, `attempts`, `expiresAt` (10 min). | N:1 `User` (cascade) |
| `TwoFactorRecovery` | Desactivación de la verificación en dos pasos sin la app ni los códigos: enlace por email (`confirmTokenHash`, 15 min), espera de 7 días (`confirmedAt`, `availableAt`), enlace "no he sido yo" (`cancelTokenHash`) y `email` de la cuenta al pedirla (si cambia, se cancela). Uno por usuario. | 1:1 `User` (cascade) |
| `PasswordReset` | Enlace de "olvidé mi contraseña", de un solo uso. | N:1 `User` |
| `EmailChange` | Cambio de email pendiente de confirmar en la nueva dirección. | N:1 `User` |
| `EmailChangeUndo` | Enlace "deshacer el cambio" enviado a la dirección antigua (7 días). | N:1 `User` |
| `RoleChange` | Auditoría de cambios de rango (de, a, quién). | N:1 `User` (objetivo y autor) |
| `SecurityEvent` | Registro de seguridad: `type`, `userId` (de quién trata, o quién actuó en las acciones del equipo; el afectado va en `metadata.targetUserId`), `ip`, `userAgent` (máx. 200 caracteres) y `metadata` JSON, nunca con contraseñas, códigos, tokens ni cookies (de un login fallido, el username de la cuenta; sin cuenta, lo escrito solo si es un email válido, y si no enmascarado). Se guarda 90 días. | N:1 `User` (`onDelete: SetNull`) |

Enum `Role`: `BASIC`, `PREMIUM`, `CONTRIBUTOR`, `MODERATOR`, `ADMIN`.

### 4.2 Catálogo de Pokémon y sets

| Modelo | Descripción |
|---|---|
| `Pokemon` | Pokémon o forma (id de PokéAPI). `slug` (id de Showdown), `speciesId`, `generation`, `types`, `pastTypes`, `abilities`, `baseStats`, datos de evolución (`evolvesInGen`, `prevoGen`), `baseSlug`, `tags` (Mythical, Restricted Legendary…), `megaStone`, `megaOrigin`, `requiredItems`, `battleOnly`, `names` (nombre en otros idiomas, de PokéAPI). |
| `PokemonTier` | Tier del Pokémon en cada generación según Showdown: singles, dobles, National Dex y `nonstandard` ("Past", "Future"…). Clave `(pokemonId, generation)`. |
| `Move`, `Item`, `Ability` | Movimientos, objetos y habilidades de Showdown, con su disponibilidad por generación (`nonstandard`) y `names` (nombre en otros idiomas, de PokéAPI). |

`names` es un JSON `{ "es": "…" }` con solo los nombres que cambian respecto al inglés (`name`), que sigue siendo el que se guarda en los equipos y se exporta a Showdown. Lo llena `npm run data:names`.
| `Learnset` | Lo que puede aprender/llevar cada Pokémon (movimientos con su origen, habilidades por generación, requisitos de eventos). 1:1 con `Pokemon`. |
| `PokemonSet` | Set recomendado: generación, `tier` (archivo de sets de Smogon), nombre, posición, rol, habilidad (y cómo se dedujo, `abilityInferred`), objeto, naturaleza, Tera Type, EVs, IVs, movimientos, `eventShiny`, `source` (`IMPORTED`/`CUSTOM`), `hidden`, edición por admin. |
| `SetProposal` | Propuesta de un colaborador (`NEW`/`EDIT`) con estado `PENDING`/`ACCEPTED`/`REJECTED` y respuesta del admin. |

Enum `MegaOrigin`: `CLASSIC`, `PRIMAL`, `LEGENDS_ZA`, `MEGA_DIMENSION`.

### 4.3 Formatos competitivos

| Modelo | Descripción |
|---|---|
| `Generation` | Generaciones 1–9. |
| `GameRuleset` | Juego o reglamento base (p. ej. Scarlet/Violet, National Dex). N:1 `Generation`. |
| `BattleFormat` | `SINGLES` o `DOUBLES`. |
| `Metagame` | Metajuego (p. ej. `gen9ou`): reglamento, formato de combate, `setSources`, `validators`. |
| `Regulation` | Regulación oficial (p. ej. VGC Regulation I). N:1 `Metagame`. |
| `FormatRules` | Tamaño de equipo, Pokémon que se llevan al combate, nivel, duplicados, Team Preview, límite de restringidos, `minSourceGen`, pesos de la Team Score. |
| `FormatRestriction` | Entrada de banlist (`POKEMON`, `TIER`, `TAG`, `MOVE`, `ABILITY`, `ITEM`, `MECHANIC`, `COMBINATION`) con acción `BAN`, `UNBAN` o `RESTRICT`. |
| `Clause` / `MetagameClause` | Cláusulas conocidas y cuáles activa cada metajuego. |

### 4.4 Equipos

| Modelo | Descripción |
|---|---|
| `Team` | Equipo guardado: dueño, nombre, descripción, generación, metajuego, regulación, tipo elegido (Monotype), `visibility` (`PRIVATE`/`PUBLIC`), `score` de la última versión, `timesFeatured` (veces que ha sido equipo del día) y `lastFeaturedAt`. |
| `TeamVersion` | Instantánea inmutable del equipo; editar crea una versión nueva. Guarda su `score`. |
| `TeamPokemon` | Miembro de una versión: hueco, Pokémon, enlace al set y **copia** del set (`setData`), tipos en esa generación, `isShiny`. |
| `UsedShinyTicket` | Tickets de tirada shiny ya canjeados (evita reutilizarlos). |
| `DailyTeam` | Equipo del día elegido para cada fecha: `date` (solo fecha, única), `teamId`, `createdAt`. Borrar el equipo borra sus días (`onDelete: Cascade`). |

### 4.5 Foro y moderación

| Modelo | Descripción |
|---|---|
| `ForumCategory` | Categoría (slug, orden, archivada). |
| `ForumTopic` | Hilo: título, resuelto, fijado, contadores, borrado lógico. |
| `ForumPost` | Mensaje (texto plano, nunca HTML), respuestas anidadas, likes, edición y borrado lógico. |
| `ForumLike` | Un like por usuario y mensaje. |
| `ForumReport` | Denuncia (`SPAM`, `HARASSMENT`, `OFFENSIVE`, `OFF_TOPIC`, `OTHER`), estado `OPEN`/`ACTIONED`/`DISMISSED`. |
| `ForumRestriction` | Restricción de acceso al foro (temporal o indefinida). |
| `ForumAppeal` | Apelación a una restricción (una por restricción). |

### 4.6 Retención de datos (limpieza diaria)

Vercel Cron llama una vez al día a `/api/cron/cleanup`, que borra o anonimiza:

- registros pendientes con más de 24 h, códigos, enlaces, sesiones y tickets caducados;
- segundos pasos de login (`TwoFactorChallenge`) y recuperaciones de la verificación en dos pasos (`TwoFactorRecovery`) caducados, y activaciones de la verificación en dos pasos sin confirmar a los 15 minutos;
- el texto de mensajes del foro borrados, a los 12 meses del borrado;
- propuestas de sets decididas, a los 12 meses;
- denuncias, restricciones, apelaciones y cambios de rango: se anonimizan a los 2 años;
- eventos del registro de seguridad (`SecurityEvent`), a los 90 días.

---

## 5. Funcionalidades

### 5.1 Landing

- Hero con un **equipo del día** (*Team of the day*): un equipo público, el mismo para todo el mundo, que cambia cada día a la 01:00 hora de España. El "día" es la fecha del último cambio de la 01:00 en Europe/Madrid (`shared/teamDay.js`); la base de datos, Redis, la CDN y el navegador usan ese mismo día, así que cambian a la vez.
- **Elección** (en el backend): la primera petición del día busca en `DailyTeam` el registro de esa fecha. Si no existe, sortea entre los equipos públicos con peso **1 / (1 + `timesFeatured`)**: un equipo que ya ha salido muchas veces tiene menos probabilidad, pero nunca cero. Si hay **más de 7** equipos públicos, se excluyen los que han salido en los **últimos 3 días**. La elección se guarda en `DailyTeam` y, en la misma transacción, se suma 1 a `timesFeatured` del equipo y se actualiza `lastFeaturedAt` (sin tocar su `updatedAt`). El resto de peticiones del día leen ese registro.
- **Peticiones simultáneas**: la fecha es única en `DailyTeam`, así que si dos peticiones sortean a la vez solo una inserción gana; la otra falla por duplicado, no suma nada y devuelve el equipo ya guardado.
- **Equipo que desaparece**: si el equipo del día se hace privado o se borra, la siguiente petición sortea otro de la misma forma y el registro del día pasa a apuntar a él (solo se cuenta el nuevo). Sin equipos públicos no se guarda nada y la respuesta es `{ day, team: null }`.
- Mientras carga, el hero y la vista previa muestran un skeleton con la forma del equipo. Si no hay equipos públicos, o la API falla y no hay nada guardado de hoy, la sección no aparece (no hay equipo de ejemplo).
- **Caché**, siempre por el mismo día:
  - **Redis**: copia del equipo tal como lo dibuja la página, construida siempre a partir del registro de `DailyTeam`, hasta la próxima 01:00. Editar, ocultar o borrar ese equipo la elimina.
  - **CDN de Vercel**: `GET /api/teams/featured` se cachea 5 minutos (`s-maxage=300`, con 60 s de `stale-while-revalidate`); en los últimos minutos antes de la 01:00 solo hasta la 01:00 y sin copia caducada, para que no se sirva el equipo de ayer después del cambio.
  - **Navegador**: copia en `localStorage` (`sp-featured-team`) junto con su día; se muestra al instante si es la de hoy (si no, se descarta) y se refresca en segundo plano. Si la API responde que ya no hay equipo, la copia se borra y la sección desaparece.
- Secciones de funcionalidades, vista previa y *About Us*, más una llamada a la acción final.

### 5.2 Create Team (planificador)

1. **Selección de formato**: generación → reglamento → singles/dobles → metajuego → regulación (si la tiene) → tipo (Monotype).
2. **Navegador de Pokémon**: solo muestra los Pokémon legales en ese formato, con sus Megas/Primal cuando el formato las permite.
3. **Set por Pokémon**:
   - un **set recomendado** (de Smogon, legal en el formato, el mejor primero), o
   - un **set hecho a mano** con el editor: habilidad, objeto, naturaleza, Tera Type, EVs, IVs y cuatro movimientos, limitados a lo que el Pokémon puede tener en esa generación y validados como lo hace Showdown.
4. **Análisis en vivo**: tabla de debilidades/resistencias, cobertura, avisos y Team Score.
5. **Guardar** (requiere cuenta): nombre, descripción y visibilidad. El backend vuelve a validar y calcula la puntuación.
6. **Borrador local**: el equipo en curso se conserva en el navegador hasta guardarlo.
7. **Importar desde Showdown**: pegar texto del teambuilder; se resuelven especies, formas y sets y se validan.

### 5.3 Exportación al teambuilder de Showdown

`shared/showdown.js` reproduce línea a línea `Teams.exportSet` de Showdown:

```
Charizard @ Charizardite Y
Ability: Blaze
Level: 50
Shiny: Yes
Tera Type: Fire
EVs: 252 SpA / 4 SpD / 252 Spe
Timid Nature
IVs: 0 Atk
- Hidden Power [Ice]
```

- Omite los valores por defecto (nivel 100, IVs 31, EVs 0); en Gens I–II usa la conversión de *Stat Exp*.
- Megas y Primal se exportan como la especie base con su piedra u orbe.
- Botones para copiar el equipo completo o un set suelto.
- **Enlace a la calculadora de daño de Showdown** con el set precargado en su cuadro de importación.

### 5.4 Generate Team

Genera un equipo completo para el formato elegido; no es aleatorio puro:

1. Primer Pokémon al azar, con más peso para los tiers fuertes.
2. Resto de huecos por construcción voraz: cada candidato se puntúa con la Team Score más heurísticas, y se elige entre los mejores para que dos ejecuciones no den el mismo equipo.
3. Varias construcciones desde el mismo líder; se queda la mejor.
4. Pasada de mejora (sustituciones mientras mejoren) y pasada de cobertura para tapar debilidades sin respuesta (salvo en Monotype).
5. Explicación de por qué entra cada Pokémon.

Solo usa Pokémon totalmente evolucionados (salvo en Little Cup) y el resultado pasa por la misma validación que un equipo hecho a mano. Cada miembro recibe su tirada shiny.

### 5.5 Análisis y Team Score

Puntuación de 0 a 100 calculada a partir de los criterios de `shared/analysis.js` (pesos por defecto, ajustables por formato con `FormatRules.analysisWeights`):

| Criterio | Peso |
|---|---|
| Cobertura ofensiva | 0,35 |
| Cobertura defensiva | 0,25 |
| Resistencias | 0,20 |
| Debilidades (penaliza las que no tienen respuesta) | 0,10 |
| Sinergia | 0,10 |

Hay un análisis *preliminar* (tipos y habilidades garantizadas) mientras se monta y uno *completo* (habilidad y movimientos del set) cuando los sets están definidos.

### 5.6 Shiny visual con probabilidad según el rango

- Es **solo cosmético**: cambia el sprite y nada más.
- La tirada se hace **en el servidor**, una vez, al añadir el Pokémon (`POST /api/teams/shiny-roll`, y dentro de Generate Team). Devuelve un **ticket firmado con HMAC** que identifica Pokémon, generación y usuario, válido para un único guardado durante 7 días. Así el navegador no puede inventarse un shiny.
- Los Pokémon con shiny bloqueado (solo salieron en eventos sin shiny) nunca salen shiny; los sets cuyos movimientos de evento obligan a ser shiny lo son siempre.
- Una vez guardado, `isShiny` no cambia aunque el usuario cambie de rango.

| Rango | Probabilidad |
|---|---|
| Sin cuenta / BASIC | La del juego: Gen I nunca; Gens II–V 1/8192; Gen VI en adelante 1/4096 |
| PREMIUM | 3 × la del juego (como el Amuleto Iris) |
| CONTRIBUTOR | 1/512 |
| MODERATOR | 1/64 |
| ADMIN | 1/6 (de media, uno por equipo de seis) |

En Gen I nunca hay shiny, sea cual sea el rango. Límites de tiradas (compartidos entre Create y Generate Team): **20 por minuto y 300 por día** por cuenta (o por IP sin cuenta). Si se superan dentro de Generate Team, el Pokémon sale normal en vez de fallar el equipo.

**Trainer card.** La tarjeta decorativa junto a las pantallas de cuenta (login, registro, elegir username tras Google/Discord, verificación, contraseña olvidada…) muestra siempre a **Mew, Jirachi y Victini**, en ese orden (`shared/trainerCard.js`). Cada uno se sortea por separado en el servidor (`GET /api/teams/trainer-card`) con la probabilidad de la tabla para el rango de la sesión y la generación más reciente; sin sesión (lo normal en estas pantallas) se usa la de BASIC. Es solo decoración: no hay ticket, no se guarda nada, no se aplica el bloqueo de shiny y no gasta las tiradas de Create/Generate Team (tiene su propio límite, 60 por minuto). Los sprites salen de PokéAPI con la estrella y los destellos de siempre; mientras llega el sorteo, o si falla, se ven los tres normales.

### 5.7 Equipos guardados, versiones y galería

- **Mis equipos** en el panel, con visibilidad y puntuación.
- **Versiones**: editar Pokémon o sets crea una versión inmutable nueva; los sets guardados no cambian aunque un admin edite después el set recomendado (salvo que el usuario pida actualizarlo).
- **View Teams**: galería de equipos públicos con búsqueda por texto, filtro por generación y formato, y orden (más nuevos, actualizados, puntuación, nombre); 12 por página.
- **Página de equipo**: miembros, sets, análisis, exportación y descarga de una **imagen PNG** del equipo (tema claro u oscuro).
- **Vista previa al compartir**: el enlace de un equipo público (`/en/teams/:id`, `/es/teams/:id`) muestra en Discord, WhatsApp, X y demás redes su nombre, formato, Pokémon, autor y la imagen PNG (Open Graph y Twitter Card). La función de Vercel (o nginx con SSI, en Docker) sirve la copia de la página compilada del idioma de la dirección (`pages/<idioma>/app.html`, con su `<html lang>`) con esas etiquetas ya puestas, a todos los visitantes: título, descripción, nombres de los Pokémon y `og:url` en ese idioma, sin esperar a que cargue la app. Los equipos privados o inexistentes, el modo mantenimiento y las consultas que fallan o tardan más de 1,5 s reciben esa copia sin tocar, con el título y la descripción genéricos en su idioma, así que no se revela si el equipo existe.
- **Comparador**: dos equipos, o dos versiones del mismo, lado a lado.

### 5.8 Perfiles y panel de usuario

- **Perfil público** `/u/:username` con sus equipos públicos.
- **Panel** (`/profile`), con módulos según el rango:

| Módulo | Rango mínimo |
|---|---|
| Profile, My Teams, Forum Activity, Statistics, Settings | BASIC |
| Advanced Statistics, Contribution History (proponer sets) | CONTRIBUTOR |
| Moderation, Reports, Forum Restrictions | MODERATOR |
| Admin overview, Users, Roles, Bans, Appeals, Forum Management, Pokémon Sets, Set Proposals, System Stats, Security log | ADMIN |

- **Settings**: cambiar email y contraseña, ver y revocar sesiones abiertas y dispositivos de confianza, y borrar la cuenta. En una cuenta creada con Google o Discord, sin contraseña, la sección de contraseña sirve para poner la primera, y el cambio de email y el borrado piden un código por email en lugar de la contraseña. **Connected accounts** vincula Google o Discord a la cuenta aunque su email sea otro (con `?intent=link` sobre las mismas rutas, sin iniciar sesión ni crear usuarios) y los desvincula con un código por email, salvo que sea la única forma de entrar.

### 5.9 Foro

Categorías, hilos con respuestas anidadas, likes, marcar como resuelto, fijar hilos (admin), editar y borrar mensajes propios, denuncias, panel de moderación, restricciones de acceso al foro y apelaciones. Los mensajes se guardan y muestran como texto plano.

### 5.10 Contribuciones de sets

Los usuarios CONTRIBUTOR proponen sets nuevos o cambios a los existentes con una nota; un ADMIN los acepta (se aplican) o rechaza, con una respuesta opcional. Los ADMIN también crean, editan, ocultan, borran y revierten sets desde el panel.

### 5.11 Página Support

`/support` explica que la web es y seguirá siendo gratuita, que todas las funciones son para todos y que la donación es opcional. Enlaza a **Buy Me a Coffee** y detalla a qué se destina el dinero: dominio, servidores (web y base de datos) y otros costes de funcionamiento. No hay pasarela de pago en la aplicación.

### 5.12 Otras páginas

Política de privacidad, aviso legal, 404, página de mantenimiento y las páginas de los flujos de email (`/verify`, `/reset-password`, `/confirm-email`, `/undo-email`). Las páginas legales están en los dos idiomas, con una nota en ambas de que, si hay diferencias, prevalece la versión en español. Los datos del titular salen de `frontend/src/pages/legal/owner.js`: el nombre y el email siempre, y el NIF/DNI y la dirección solo si están rellenos (si están vacíos, no aparece la línea). La tabla de cookies y almacenamiento del navegador de la política de privacidad (`frontend/src/pages/legal/storage.js`) se comprueba con un test contra el código, en los dos sentidos: cada clave de `localStorage`, `sessionStorage` o cookie que se usa tiene que estar en la tabla, y la tabla no puede listar nada que ya no se use (las cookies de Google Analytics, que pone Google y no nuestro código, van marcadas como suyas).

**Cookies y analítica.** Con `VITE_GA_ID` (solo en producción) hay Google Analytics 4 en el modo básico de Consent Mode v2 (`frontend/src/lib/analytics.js`): `gtag.js` no se carga ni se envía nada hasta que el visitante acepta «Analítica». Los cuatro tipos de consentimiento empiezan en `denied` y al aceptar solo pasa a `granted` `analytics_storage`, sin Google Signals ni personalización de anuncios. `gtag` se define en un módulo propio y el script se carga como archivo, sin scripts inline. La app envía una vista de página en cada cambio de ruta, con la dirección sin query ni hash (sin tokens ni `?version=`), el perfil público como `/u/:username` y sin títulos escritos por usuarios. De login, registro, `/signup/username`, `/link-account`, las páginas de los flujos de email, el panel (`/profile/…`, Ajustes y administración incluidos) y la creación o edición de un equipo no se recoge nada: si se entra directamente, `gtag.js` no se carga, y si se llega navegando dentro de la app, el envío queda cortado con `ga-disable-<ID>`. Las páginas públicas de equipo y la comparación sí cuentan. El panel de cookies (`CookieConsent.jsx`) es propio: una barra inferior que no tapa el contenido (la página reserva su altura), con «Aceptar», «Rechazar» y «Configurar» iguales; en «Configurar», «Necesarias» (siempre activas, sin casilla) y «Analítica» (desmarcada). Toma el foco al abrirse, se maneja con teclado (Escape vuelve atrás) y sigue el tema. La elección se guarda en `sp-consent` (localStorage, con versión de las categorías y fecha) y se vuelve a preguntar a los 12 meses o si cambia la versión. «Configurar cookies», en el pie, la reabre; retirar el consentimiento corta el envío y borra `_ga` y `_ga_<ID>` y, si `gtag.js` ya se había cargado, recarga la página para que no quede nada de Google en ella (`gtag.js` retiene las vistas unos segundos antes de enviarlas en lote, y ni `ga-disable` ni el consentimiento `denied` las descartan). En las páginas excluidas no hace falta: lo único que puede salir estando ya en ellas son las vistas retenidas de las páginas anteriores, con su dirección limpia, y `ga-disable` impide cualquier evento nuevo. Sin `VITE_GA_ID` (desarrollo, tests, Docker) no hay analítica, ni panel, ni enlace. La política de privacidad lo explica en su sección `#cookies`, a la que enlaza el panel.

### 5.13 Idiomas

- **Idiomas**: inglés (por defecto) y español.
- **El idioma va en la URL**: todas las páginas llevan prefijo (`/en/…`, `/es/…`) y el idioma de la página es siempre el de su dirección; `/api/…` no cambia. El router del frontend usa el prefijo como `basename`, así que todos los enlaces y navegaciones internas lo conservan, y `<html lang>` lo sigue.
- **Direcciones sin idioma** (la raíz, enlaces antiguos de correos o compartidos: `/teams/:id`, `/verify?token=…`, `/privacy`…): el servidor responde con un **302** a la misma dirección, con su query, en el idioma del visitante (`shared/languageRoute.js`): 1) la cookie `sp-lang` que dejó la última página con prefijo; 2) si no, el primer idioma de la lista de `Accept-Language`, por orden de preferencia (`q`), que tenga la web (`fr, es;q=0.8` → español); 3) si no hay `Accept-Language` o no incluye ningún idioma de la web, el país de `x-vercel-ip-country` (países de habla hispana → español); 4) si no, inglés. En Vercel lo hace la función de Express, a la que `vercel.json` manda esas direcciones; con Docker, nginx; en local, un plugin de Vite con la misma función. La respuesta lleva `Cache-Control: private, no-store` y `Vary: Cookie, Accept-Language`.
- **Cambiar de idioma**: un enlace discreto en el pie ("English · Español") lleva a la misma página, con su query, en el otro idioma. No hay selector en la barra de navegación.
- **Cuenta**: cada página con prefijo deja su idioma en la cookie `sp-lang` (un año) y, con sesión iniciada, si `User.preferredLanguage` es otro, lo actualiza (`PUT /api/users/me/language`) para que los correos salgan en ese idioma.
- **Enlaces que salen del servidor**: los correos enlazan a páginas en el idioma del destinatario (`/es/verify?token=…`); las vueltas de Google y Discord (login, `/signup/username`, `/link-account`, `oauth_error`, Connected accounts) van al idioma de la página donde se pulsó el botón (el botón envía `lang`), o al de la cookie, o al de la cuenta.
- **SEO**: las páginas públicas (`shared/seoPages.js`: inicio, crear y generar equipo, ver equipos, foro, login, registro, Support y las dos legales) tienen título y meta description propios en cada idioma (`seo` en los archivos de idioma). La build escribe una copia de `app.html` por página e idioma (`frontend/vite-plugins/pageHeads.js`) con todo eso ya en el HTML, sin esperar a que se ejecute la app: `<html lang>`, título, descripción, `canonical` en su idioma, `<link rel="alternate" hreflang>` para `en`, `es` y `x-default` (la dirección sin idioma, que redirige según el visitante) y Open Graph/Twitter Card en su idioma; y una copia por idioma para el resto de páginas, con su `lang` y la vista previa genérica en ese idioma, que es también la base de las páginas de equipo (§5.7, vista previa al compartir). Al navegar, la app mantiene el `canonical`, los `hreflang` y la descripción de cada página. La build genera también `robots.txt` (todo se puede rastrear menos `/api/`, salvo `/api/share/`, las imágenes de los equipos) y `sitemap.xml` con cada página pública en los dos idiomas y sus alternativas; los dos necesitan `VITE_PUBLIC_URL` para las direcciones absolutas.
- **Textos**: todos los de la interfaz (navegación, páginas, formularios, mensajes, títulos de pestaña, textos alternativos y `aria-label`) están en `shared/locales/<idioma>.json`, organizados por página o sección. Cada idioma es un trozo aparte que solo se descarga si se usa. Los términos competitivos se dejan como los usa la comunidad (set, lead, OU, Tier, switch-in…).
- **Errores**: el backend responde con códigos (`INVALID_CREDENTIALS`, `WRONG_CODE`…) y parámetros, y el frontend los pone en palabras en el idioma elegido; lo mismo los mensajes de validación y análisis de `shared/`.
- **Fechas y números** con `Intl` en el idioma elegido.
- **Datos de Pokémon**: los nombres de Pokémon, movimientos, objetos y habilidades se muestran en el idioma elegido con los nombres oficiales de PokéAPI (columna `names`, servida por `GET /api/pokemon/names/:language`), y en inglés si falta alguno. Las formas usan el nombre de la forma de PokéAPI ("Rotom Lavado", "Mega-Charizard X"); si PokéAPI solo nombra la forma, se antepone la especie ("Rattata (Forma de Alola)"). Tipos y naturalezas están en los archivos de idioma. Los buscadores encuentran por el nombre en el idioma elegido y por el inglés, sin distinguir acentos ni mayúsculas. **La exportación a Showdown siempre va en inglés.**
- **Sin traducir**: lo que escriben los usuarios (equipos, mensajes del foro) y los nombres y descripciones de las categorías del foro, que crean los admins.
- **Añadir un idioma**: crear `shared/locales/<código>.json` con las mismas claves que `en.json` (un test comprueba que no falte ninguna) y ejecutar `npm run data:names` para los nombres de Pokémon. La lista de idiomas sale de esa carpeta, en la web, en el backend y en la redirección, y su prefijo funciona solo (`vercel.json` y nginx aceptan cualquier prefijo de dos letras). Si debe elegirse por país, se añaden sus países a `COUNTRY_LANGUAGES` en `shared/languageRoute.js`.

---

## 6. Usuarios y rangos

Los rangos son jerárquicos (cada uno hereda los permisos del anterior) y se asignan **manualmente** (un ADMIN desde el panel o el script `user:role`). Todos los cambios quedan auditados en `RoleChange`.

| Rango | Límite de equipos guardados | Diferencias |
|---|---|---|
| **BASIC** | 3 | Rango por defecto al registrarse. Funcionalidad completa del planificador, generador, foro y panel básico. |
| **PREMIUM** | 3 | **Solo cosmético**: un agradecimiento (p. ej. tras una donación). Mismo límite que BASIC y sin estadísticas avanzadas; cambia el aspecto del perfil y triplica la probabilidad de shiny. |
| CONTRIBUTOR | 20 | Estadísticas avanzadas y propuestas de sets. |
| MODERATOR | 50 | Moderación del foro (denuncias, restricciones). |
| **ADMIN** | Sin límite | Administración de usuarios y rangos, sets, propuestas, apelaciones, categorías del foro y estadísticas del sistema. |

Cuando se alcanza el límite, guardar un equipo nuevo responde 403 ("Delete a team to save a new one"). La comprobación va en una transacción *Serializable* para que dos guardados simultáneos no superen el límite.

---

## 7. Diseño

### 7.1 Paleta de colores

Se define en un único sitio (`shared/palette.js`) y se genera en `frontend/src/styles/tokens.css` con `npm run tokens`. El tema sigue la preferencia del sistema y se puede cambiar con un interruptor (se aplica antes de pintar para evitar parpadeos). Un test comprueba que todo el texto tenga un contraste de al menos 4,5:1.

**Tema claro**: tres colores base (Merino, Rock Blue y Venice Blue) y sus mezclas.

| Token | Color | Uso |
|---|---|---|
| `--bg` | `#F5EEDD` (Merino) | Fondo de página |
| `--accent` | `#16587B` (Venice Blue) | Botones principales, enlaces, títulos, elementos activos |
| `--positive` | `#84B3CE` (Rock Blue) | Rellenos y bordes (nunca texto) |
| `--ink` | `#0E2A3A` | Texto principal (13:1 sobre Merino) |
| `--ink-soft` / `--ink-faint` | mezclas de `--ink` con el fondo | Texto secundario y metadatos |
| `--surface` / `--surface-2` | Rock Blue al 14 % / 26 % sobre Merino | Tarjetas y bandas |
| `--line` / `--line-strong` | Rock Blue al 50 % / Rock Blue | Bordes |
| `--danger` | `#A8201A` | Errores y acciones destructivas |

**Tema oscuro**: la misma identidad azul sobre grises pizarra.

| Token | Color | Uso |
|---|---|---|
| `--bg` | `#13171B` | Fondo de página |
| `--surface` | `#1B2127` | Tarjetas |
| `--surface-2` | `#232A31` | Botones secundarios, hovers |
| `--line` | `#2E3740` | Bordes |
| `--ink` | `#ECE8DF` | Texto |
| `--ink-soft` | `#9AA5AE` | Texto secundario |
| `--accent-ink` / `--positive` | `#7FB2D0` | Enlaces, foco, acentos |
| `--accent` | `#2F6F93` | Botones principales (texto `#F5F1E8`) |
| `--danger` | `#FF5C5C` | Errores |

### 7.2 Tipografía

Todas las fuentes van **autoalojadas** (WOFF2 en el frontend y TTF en el backend para la imagen PNG), con licencia OFL.

| Rol | Fuente | Pesos |
|---|---|---|
| Títulos (`--font-display`) | **Schibsted Grotesk** | 900 en títulos grandes (hero, h1, h2 grandes); 700 en títulos pequeños y nombres de equipo |
| Texto, botones, navegación (`--font-body`) | **Geist** | 400–600 |
| Etiquetas, metadatos, números (`--font-mono`) | **Geist Mono** | 500 |

Escala: cuerpo de 17 px, etiquetas en mayúsculas de 11 px y titular del hero fluido con `clamp(3.1rem, 7.4vw, 5.5rem)`.

### 7.3 Accesibilidad y responsive

Diseño adaptable a móvil, navegación con teclado y foco visible, animaciones desactivadas con `prefers-reduced-motion` y textos alternativos para los iconos. Los títulos van en orden (cada nivel después del anterior) y las animaciones mueven solo `transform` y `opacity` (también el brillo de los esqueletos de carga), que el navegador anima sin repintar.

### 7.4 Rendimiento

Objetivo: 90 o más en las cuatro categorías de Lighthouse (Performance, Accessibility, Best Practices y SEO) en modo móvil, en las páginas principales y en los dos idiomas. `npm run lighthouse` (en la raíz del repo, `scripts/lighthouse.js`) lo mide contra producción u otra dirección (`--url`), con la mediana de varias pasadas (`--runs`) o el tema oscuro (`--dark`), y guarda los informes en `.lighthouse/`. Contra producción espera 60 s entre páginas (`--pause`) y, si el firewall de Vercel responde con un 403 (su desafío, que Chrome sin interfaz no pasa), para y lo dice en vez de seguir midiendo.

- **Código por páginas**: la landing, la 404 y el mantenimiento van con la app; cada página carga su código al abrirla (`React.lazy` y `Suspense`). GSAP solo lo cargan crear y generar equipo, y cada idioma es un trozo aparte.
- **HTML por idioma y página**: cada copia de `app.html` precarga (`modulepreload`) el archivo de su idioma, que la app necesita antes de su primer render, y las dos fuentes principales (Geist y Schibsted Grotesk latinas, `preload`). La de cada página pública precarga además el código de esa página y sus estilos (sin esperar a que se ejecute el script principal) y, si enseña sprites al abrirse (inicio, ver equipos, login y registro), abre antes la conexión con el servidor de las imágenes (`preconnect`).
- **Fuentes**: WOFF2 autoalojadas, un archivo por alfabeto (`unicode-range`), `font-display: swap` y solo los pesos que se usan.
- **Imágenes de PokéAPI**: con `width` y `height` (sin saltos de la página al cargar) y `loading="lazy"` salvo las que se ven al entrar; no bloquean el primer render.
- **Caché**: los archivos con hash (`/assets/`) se sirven con `Cache-Control: public, max-age=31536000, immutable`; las páginas, siempre revalidadas. La API responde con `Cache-Control: no-store` salvo en lo que es igual para todos: formatos y nombres de Pokémon (`public, max-age=300`), la imagen de un equipo público (`public, max-age=300`) y el equipo del día (`s-maxage` para la CDN de Vercel). Nada que dependa de la sesión puede quedar en una caché compartida, y los errores nunca se cachean.
- **Entrada de la landing desde `opacity: 0.01`, no desde 0** (`hero-rise` en `Hero.css`): a la vista es el mismo fundido, pero Chrome no tiene en cuenta para el LCP el texto pintado con opacidad 0. Con 0, el título dejaba de contar y el LCP pasaba a ser un sprite del hero, que llega más tarde: en Lighthouse móvil, `/en` bajaba a 74 (LCP 4,5 s), y con 0.01 da 97 en local (LCP 0,9 s). No hay que "corregirlo" a 0; `heroMotion.test.js` falla si alguien lo hace.

### 7.5 Correos

Los 16 emails transaccionales se envían en el idioma de la cuenta y comparten una plantilla HTML común con la identidad de la web: fondo Merino, tarjeta blanca de 560 px, cabecera Venice Blue con "Showdown Planner" en texto y detalles en Rock Blue. Está maquetada con tablas y estilos en línea para que se vea bien en Gmail, Outlook y móvil, también en modo oscuro, y siempre se envía con su versión en texto plano. Los códigos aparecen grandes en Geist Mono (con respaldo monoespaciado) junto a su caducidad. Detalle en `Showdown_Planner_Verificacion_Email.md` (§8).

---

## 8. API

Base: `https://showdownplanner.com/api`. JSON, cuerpo máximo de 20 kB y autenticación por cookie de sesión. Las peticiones que modifican datos se rechazan (403) si llegan desde un `Origin` no permitido.

### 8.1 Sistema

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/health` | Estado y modo mantenimiento |
| GET | `/cron/cleanup` | Limpieza diaria (solo Vercel Cron, con `Authorization: Bearer`) |

### 8.2 Autenticación (`/auth`)

| Método | Ruta | Descripción |
|---|---|---|
| POST | `/auth/register` | Inicia el registro y envía el enlace de verificación |
| POST | `/auth/verify/preview` | Datos del registro pendiente del enlace |
| POST | `/auth/verify` | Confirma el registro con la contraseña y crea la cuenta |
| POST | `/auth/resend-verification` | Reenvía el enlace (con Turnstile). Responde igual exista o no el email, y solo escribe a un registro pendiente |
| POST | `/auth/login` | Primer paso: identificador y contraseña. Una cuenta solo de Google o Discord recibe el mismo error genérico que una contraseña incorrecta |
| POST | `/auth/login/verify-code` | Segundo paso: código de 6 dígitos |
| POST | `/auth/login/verify-totp` | Segundo paso de una cuenta con verificación en dos pasos: código de la app (`{ code, rememberDevice }`). Un mismo código entra una sola vez; 5 intentos por challenge, 10 por IP y 10 fallos por cuenta cada 15 min |
| POST | `/auth/login/verify-recovery` | O un código de recuperación, que se gasta: responde `remaining` y avisa por email |
| POST | `/auth/login/resend-code` | Reenvía el código de login |
| GET | `/auth/google`, `/auth/discord` | "Continue with Google / Discord": guarda el `state` y el `code_verifier` PKCE en una cookie y redirige al proveedor con el `code_challenge` (S256). Con `?intent=link` y la sesión iniciada, vincula esa cuenta al usuario desde Settings |
| GET | `/auth/google/callback`, `/auth/discord/callback` | Vuelta del proveedor: canjea el `code` con el `code_verifier` e inicia sesión, lleva a `/link-account` si el email verificado ya tiene cuenta (código a esa cuenta) o lleva a elegir username; los errores vuelven a `/login?oauth_error=` |
| GET / POST | `/auth/oauth/signup` | Registro con Google o Discord pendiente: sus datos, y crearlo con el username elegido |
| GET | `/auth/oauth/accounts` | Cuentas conectadas del usuario: proveedor, si está vinculado, su email y si se puede desvincular |
| POST | `/auth/oauth/unlink/request`, `/auth/oauth/unlink/confirm` | Desvincular Google o Discord con código por email |
| GET / POST | `/auth/oauth/link`, `/auth/oauth/link/confirm`, `/link/resend`, `/link/cancel` | Vinculación por email pendiente (cookie `oauth_link`, 15 min): sus datos, confirmarla con el código enviado a la cuenta (vincula e inicia sesión), reenviar el código o cancelarla |
| POST | `/auth/logout` | Cierra la sesión |
| GET | `/auth/me` | Usuario actual (o `null`) |
| GET / DELETE | `/auth/devices`, `/auth/devices/:id` | Lista y revoca dispositivos de confianza |
| POST | `/auth/password/forgot`, `/auth/password/reset` | Recuperación de contraseña |
| POST | `/auth/password/change/request`, `/auth/password/change/confirm` | Cambio de contraseña con código |
| POST | `/auth/email/change/request`, `/preview`, `/confirm` | Cambio de email |
| POST | `/auth/email/undo/preview`, `/confirm` | Deshacer un cambio de email |
| POST | `/auth/account/delete/request`, `/confirm` | Borrado de cuenta con código |

### 8.3 Usuarios

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/users/me/sessions` | Sesiones abiertas |
| DELETE | `/users/me/sessions`, `/users/me/sessions/:id` | Cierra las demás sesiones o una concreta |
| PUT | `/users/me/language` | Guarda en la cuenta el idioma de la página (para los correos) |
| GET | `/users/:username` | Perfil público (60/min por IP) |

### 8.4 Formatos y Pokémon

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/formats/generations`, `/formats/battle-formats`, `/formats/metagames`, `/formats/regulations` | Catálogo de formatos (cacheable) |
| GET | `/formats/metagames/:id` | Configuración completa de un formato (reglas, banlist, cláusulas) |
| POST | `/formats/validate-team` | Valida un equipo |
| GET | `/pokemon` | Pokémon legales en el formato indicado |
| GET | `/pokemon/sets?ids=` | Sets recomendados legales (hasta 12 Pokémon) |
| GET | `/pokemon/:id/options` | Opciones para un set hecho a mano |
| GET | `/pokemon/names/:language` | Nombres de Pokémon, movimientos, objetos y habilidades en ese idioma, por su nombre inglés (cacheable) |
| POST | `/pokemon/import` | Importa un equipo en texto de Showdown |

### 8.5 Equipos, generador y compartir

| Método | Ruta | Descripción |
|---|---|---|
| GET | `/teams/mine` | Equipos del usuario |
| GET | `/teams/mine/insights` | Estadísticas avanzadas (CONTRIBUTOR+) |
| GET | `/teams/public`, `/teams/public/formats` | Galería pública (120/min por IP) y formatos con equipos |
| GET | `/teams/featured` | Equipo del día: `{ day, team }` (`team: null` si no hay equipos públicos) |
| POST | `/teams/shiny-roll` | Tirada shiny con ticket firmado |
| GET | `/teams/trainer-card` | Mew, Jirachi y Victini de la trainer card, cada uno con su tirada shiny (sin ticket) |
| POST | `/teams` | Guarda un equipo nuevo (crear, editar y restaurar comparten un límite de 30/min y 300/h por usuario) |
| GET | `/teams/:id`, `/teams/:id/versions` | Equipo y sus versiones |
| POST | `/teams/:id/versions` | Nueva versión (restaura una anterior; las versiones nunca se borran) |
| PATCH / DELETE | `/teams/:id` | Edita los metadatos o borra el equipo |
| POST | `/generator/generate` | Generate Team |
| GET | `/share/teams/:id`, `/share/teams/:id/image.png` | Metadatos de vista previa e imagen PNG de un equipo público |
| GET | `/share/page/:id?lang=` | La página de un equipo (la página compilada con su vista previa), llamada directamente; Express sirve lo mismo en `/:lang/teams/:id`, que es lo que llega de Vercel |
| GET | cualquier página sin idioma (fuera de `/api`) | 302 a la misma dirección en el idioma del visitante (ver §5.13) |

### 8.6 Foro, moderación, contribuciones y administración

| Prefijo | Rango | Rutas principales |
|---|---|---|
| `/forum` | Público / con sesión | `GET /categories`, `GET/POST /topics`, `GET/PATCH/DELETE /topics/:id`, `POST /topics/:id/replies`, `PATCH/DELETE /posts/:id`, `POST/DELETE /posts/:id/like`, `POST /posts/:id/report`, `GET /me`, `/me/activity`, `GET/POST /me/appeals` |
| `/moderation` | MODERATOR | `GET /overview`, `GET /reports`, `POST /posts/:id/resolve`, `GET /posts`, `GET/POST /restrictions`, `DELETE /restrictions/:id` |
| `/contributions` | CONTRIBUTOR | `GET /pokemon`, `/catalog`, `/sets`, `GET/POST /`, `DELETE /:id` |
| `/admin` | ADMIN | `GET /stats`, `GET /users`, `GET /users/:id`, `PATCH /users/:id/role`, `DELETE /users/:id/sessions`, `GET /role-changes`, `GET /security-events` (registro de seguridad: `?page`, `type`, `user`, `ip`, más avisos de IPs y cuentas con muchos fallos en la última hora), `GET/POST/PATCH /forum/categories`, `GET /appeals`, `POST /appeals/:id/decision`, CRUD de `/sets` (+ `/:id/revert`), `GET /sets/proposals`, `POST /sets/proposals/:id/decision` |

---

## 9. Seguridad (resumen)

- Contraseñas con **argon2id** (parámetros OWASP), recalculadas al iniciar sesión si cambian los parámetros; comparación en tiempo constante.
- Login en **dos pasos** con código por email, salvo en dispositivos de confianza. Con **Google o Discord** no hay código (el proveedor ya ha comprobado la identidad), pero la sesión y el límite de fallos son los mismos; una cuenta existente solo se vincula si el proveedor ha verificado el email y su dueño escribe el código que se le envía; el `state` en cookie impide el login CSRF y PKCE (S256) protege el canje del `code`.
- Sesiones de servidor con token aleatorio de 32 bytes; en la base de datos solo se guarda su SHA-256. Cookies `HttpOnly`, `Secure`, `SameSite=Lax` y con prefijo `__Host-` / `__Secure-`.
- Comprobación de `Origin` contra CSRF, más `helmet` en la API.
- **CSP** y cabeceras de seguridad para la web en `vercel.json` (`default-src 'self'`, solo Turnstile y `www.googletagmanager.com` como scripts externos, imágenes de `raw.githubusercontent.com`, y para GA4 `*.google-analytics.com` y `*.analytics.google.com` en `img-src`/`connect-src`, sin `'unsafe-inline'`; `frame-ancestors 'none'`, `X-Frame-Options: DENY`, `nosniff`, `Permissions-Policy`, `Cross-Origin-Opener-Policy: same-origin` y HSTS de dos años con `includeSubDomains`, sin `preload`). Las páginas de equipo, la API y el nginx de Docker usan los mismos valores (`backend/src/lib/security-headers.js`; los tests comprueban que coinciden).
- Rate limiting en Upstash Redis (tablas en `Showdown_Planner_Verificacion_Email.md` §7: autenticación, guardado de equipos, búsquedas del foro, perfiles…) y Cloudflare Turnstile en los formularios públicos.
- Validación con Zod en todas las entradas, y revalidación de equipos en el servidor.

Más detalle en `Showdown_Planner_Verificacion_Email.md`.

---

## 10. Despliegue

### 10.1 Vercel

- **Instalación**: `npm ci` en `backend/` y `frontend/`.
- **Build**: `prisma generate` (backend) + `vite build` (frontend). Salida: `frontend/dist`.
- **Función**: `api/index.js` (Node 24), que incluye el cliente Prisma generado, `shared/`, las fuentes, la lista de dominios desechables, el generador, `lib/` y las copias por idioma de la página compilada, `frontend/dist/pages/*/app.html`, para las páginas de equipo (si faltara la de un idioma, la pide una vez a `PUBLIC_URL`). La build guarda `index.html` como `app.html` para que Vercel no lo sirva directamente en `/` y la raíz llegue a la redirección de idioma.
- **Rewrites**: `/api/(.*)` → `/api`; `/:lang([a-z]{2})/teams/:id(c[a-z0-9]{24})` → `/api`, la función, que recibe la URL original (la página del equipo con su vista previa y las mismas cabeceras de seguridad que el resto; solo para ids de equipo, que son cuid, así que `/es/teams/compare` sigue siendo estática); `/:lang(en|es)` → `/pages/:lang/index.html`, `/:lang(en|es)/:page(…)` (cada página pública) → `/pages/:lang/:page/index.html` y `/:lang(en|es)/(.*)` → `/pages/:lang/app.html` (las copias por idioma y página, §5.13); `/:lang([a-z]{2})` y `/:lang([a-z]{2})/(.*)` → `/app.html` (cualquier otro prefijo: la app muestra su 404); el resto (direcciones sin idioma) → `/api`, que responde con el 302 al idioma del visitante. Un test del frontend comprueba que los idiomas y páginas de esas reglas son los de `shared/locales` y `shared/seoPages.js`.
- **Cabeceras**: CSP, `Permissions-Policy`, COOP, HSTS y el resto de cabeceras de seguridad en todo lo que no es `/api/` (la API pone las suyas con `helmet`); caché inmutable de un año en `/assets/`.
- **Cron**: `GET /api/cron/cleanup` todos los días a las 03:00 UTC.
- **Región**: `fra1` (Fráncfort).

### 10.2 Base de datos (Neon)

- `DATABASE_URL` = conexión *pooled* (la que usa la app).
- `DIRECT_URL` = conexión directa, que necesita `prisma migrate deploy`.
- Las migraciones y la carga de datos se lanzan aparte, antes de desplegar código con migraciones nuevas: `prisma migrate deploy`, `npm run data:formats`, `npm run data:import` y `npm run data:names`. Las migraciones que solo añaden columnas con valor por defecto (como la de idiomas) no rompen el código que ya está desplegado, así que se aplican antes del push.

### 10.3 Dominio y email

- DNS del dominio en Cloudflare, apuntando a Vercel.
- Dominio `showdownplanner.com` verificado en Brevo (SPF, DKIM y, recomendado, DMARC) para enviar desde una dirección del propio dominio.

### 10.4 Variables de entorno

Solo nombres; los valores nunca se publican.

**Backend (Vercel Function)**

| Variable | Obligatoria | Para qué |
|---|---|---|
| `DATABASE_URL` | Sí | Conexión a PostgreSQL (Neon *pooled*) |
| `DIRECT_URL` | Solo para migraciones | Conexión directa de Neon para la CLI de Prisma |
| `NODE_ENV` | Sí (`production`) | Activa cookies seguras y las comprobaciones de producción |
| `CLIENT_ORIGIN` | Sí | Orígenes permitidos (https) |
| `PUBLIC_URL` | Recomendable | Base de los enlaces de los emails, de las vistas previas y de las redirect URI de Google y Discord (vacía: el primer `CLIENT_ORIGIN`) |
| `TRUST_PROXY` | Sí | Número de proxies delante (en Vercel, 1) para la IP real |
| `CODE_SECRET` | Sí (32+ caracteres) | Clave HMAC de los códigos por email, de los códigos de recuperación y de los tickets shiny |
| `TOTP_ENCRYPTION_KEY` | Sí (32 bytes en base64) | Clave AES-256-GCM de los secretos TOTP de la verificación en dos pasos. Fuera de producción, vacía desactiva la 2FA (503). No se puede cambiar ni perder mientras haya cuentas con 2FA |
| `CRON_SECRET` | Sí en Vercel | Secreto de Vercel Cron para `/api/cron/cleanup`; en producción, 32 caracteres o más (si no, la API no arranca) |
| `REDIS_URL` | Sí en Vercel | Upstash Redis para rate limits y contadores |
| `SMTP_URL` | Sí | SMTP principal (Brevo) |
| `SMTP_URL_FALLBACK` | Opcional | SMTP de respaldo |
| `MAIL_FROM` | Sí | Remitente del dominio verificado |
| `MAIL_DAILY_LIMIT` | Opcional (380 por defecto) | Tope diario propio de emails |
| `TURNSTILE_SECRET_KEY` | Sí | Secreto de Cloudflare Turnstile |
| `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET` | Opcionales | App OAuth de Google; sin ellas no se ofrece ese botón. Redirect URI: `PUBLIC_URL` + `/api/auth/google/callback` |
| `DISCORD_CLIENT_ID`, `DISCORD_CLIENT_SECRET` | Opcionales | App OAuth de Discord; igual, con `/api/auth/discord/callback` |
| `MAINTENANCE_MODE`, `MAINTENANCE_UNTIL` | Opcionales | Modo mantenimiento |
| `GENERATOR_WORKERS` | Opcional | Hilos de Generate Team |
| `PORT` | Solo fuera de Vercel | Puerto del servidor Express |

**Frontend (build de Vite)**

| Variable | Para qué |
|---|---|
| `VITE_TURNSTILE_SITE_KEY` | Clave pública del widget Turnstile |
| `VITE_PUBLIC_URL` | URL absoluta de la imagen de vista previa en `index.html` |
| `VITE_API_URL` | Base de la API si no es el mismo origen (en producción, mismo dominio) |
| `VITE_MAINTENANCE`, `VITE_MAINTENANCE_UNTIL` | Mantenimiento forzado en la propia web |
| `VITE_GA_ID` | Opcional: ID de medición de Google Analytics 4 (`G-…`). Sin ella no hay analítica ni panel de cookies |

En producción la API se niega a arrancar si falta `DATABASE_URL`, si `CODE_SECRET` tiene menos de 32 caracteres, si `TOTP_ENCRYPTION_KEY` falta o no son 32 bytes en base64 o si `CLIENT_ORIGIN`/`PUBLIC_URL` no usan `https://`.

---

## 11. Datos de Pokémon

Los datos se importan con scripts y no se editan a mano (salvo los sets, desde el panel de admin):

| Script | Fuente | Qué carga |
|---|---|---|
| `data:formats` | `formats-catalog.js` + Showdown | Generaciones, reglamentos, metajuegos, regulaciones, reglas, banlists y cláusulas |
| `data:import` | PokéAPI, Showdown, Smogon (pkmn) | Pokémon, formas, tiers, evoluciones, movimientos y sets recomendados |
| `data:moves` | Showdown | Todos los movimientos, también los que ningún set de Smogon usa |
| `data:learnsets` | Showdown | Learnsets, objetos, habilidades y eventos |
| `data:abilities` | Estadísticas de uso de Smogon | Habilidad deducida para los sets que no la indican |
| `data:event-ivs` | Showdown (eventos) | IVs de los sets que deben venir de un evento y si el set obliga a ser shiny o a no serlo |
| `data:names` | PokéAPI (GraphQL) | Nombres de Pokémon, formas, movimientos, objetos y habilidades en los otros idiomas de `shared/locales`. Cuatro consultas, con caché local ignorada por git (`backend/.cache/pokeapi/`), pausas entre consultas y reintentos; repetirlo no escribe nada que no haya cambiado (`--refresh` vuelve a preguntar a PokéAPI) |
| `data:disposable` | Lista pública | Dominios de email desechables |

Otros scripts de mantenimiento: `teams:rescore` (recalcula la Team Score de las versiones guardadas), `teams:import` (copia los equipos de un usuario de una base de datos a otra, p. ej. de desarrollo a producción, sin repetir los que ya existen), `og-image` (regenera la imagen de vista previa de los enlaces), y `email:preview` / `email:send-test` (generan los 16 correos en cada idioma en archivos locales o los envían a un Mailpit local para revisarlos, sin pasar por el proveedor real).

---

## 12. Calidad

- Tests del backend con `node --test` sobre una base de datos de test separada (se niegan a correr si su nombre no termina en `_test`).
- Tests del frontend con Vitest y Testing Library.

---

## 13. Pendiente / próximas mejoras

- **Megas de Pokémon Legends: Z-A** (juego base y DLC Mega Dimension): importadas, pero ningún formato las permite todavía, porque Showdown las marca como "Future".
- **Validación de sets hechos a mano**: hay casos que el validador de Showdown rechaza y la app aún no detecta (cadenas de crianza con movimientos huevo incompatibles, combinaciones de movimientos de evento distintos, incompatibilidades de movimientos de Dream World o de transferencia, nivel mínimo de los movimientos de nivel en Little Cup, algunas habilidades ocultas, límite de Sketch para movimientos de evento). Ver `Showdown_Planner_Modalidades_Competitivas.md`.
- **Cláusulas de Baton Pass avanzadas** (Baton Pass Stat, One Boost Passer, Speed Pass): no se modelan. Donde se aplican, simplemente no se ofrecen sets con Baton Pass.
- **Sets recomendados que faltan**: algunos tiers o temporadas de VGC no tienen archivo de sets publicado por Smogon. En esos formatos los Pokémon sin set recomendado se montan a mano.
