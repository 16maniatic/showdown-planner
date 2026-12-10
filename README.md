# Showdown Planner

> **Nota:** el código fuente de Showdown Planner es privado. Este repositorio solo contiene la
> documentación del proyecto. La web está en funcionamiento en **https://showdownplanner.com**.

Aplicación web para crear, analizar, generar y compartir equipos de Pokémon competitivo, con las
reglas de cada generación y modalidad tal como las aplica el validador de
[Pokémon Showdown](https://pokemonshowdown.com/). Es el Trabajo de Fin de Grado del ciclo de
Desarrollo de Aplicaciones Web.

En producción en **https://showdownplanner.com** (Vercel + Neon). La aplicación es gratuita; las
donaciones voluntarias de la página Support no desbloquean nada.

## Documentación

| Documento | Contenido |
| --- | --- |
| [Especificación completa](Showdown_Planner_Especificacion_Completa.md) | Descripción general, stack, arquitectura, modelo de datos, funcionalidades, rangos, diseño, API y despliegue. |
| [Modalidades competitivas](Showdown_Planner_Modalidades_Competitivas.md) | Formatos y generaciones, criterio de legalidad, recomendaciones de sets y validaciones de equipo. |
| [Verificación por email](Showdown_Planner_Verificacion_Email.md) | Registro, código de inicio de sesión, contraseñas, cambio de email, rate limiting y medidas de seguridad. |

## Qué permite hacer

- **Crear equipos** para cualquier generación (I–IX) y formato (Smogon, VGC, Battle Stadium, Little
  Cup, Monotype, National Dex…), con los sets recomendados de Smogon o con sets propios que se
  validan igual que en Showdown (movimientos, habilidades, eventos, Poder Oculto, objetos que fuerzan
  una forma…). Las Megas de Legends: Z-A están importadas, pero ningún formato las permite todavía
  (Showdown las marca como "Future").
- **Analizar** cada equipo: debilidades compartidas, resistencias, cobertura ofensiva y una
  puntuación (Team Score) con los pesos de la especificación.
- **Generar equipos** automáticamente: el primer Pokémon al azar y el resto elegidos para
  complementarlo, siempre legales en el formato.
- **Importar y exportar** en el formato de texto de Showdown, y enlazar a su calculadora de daño.
- **Versiones** de cada equipo, comparación entre versiones o equipos, equipos públicos e imagen
  descargable de cada equipo.
- **Shiny cosmético**: la tirada se hace en el servidor al añadir cada Pokémon, con una probabilidad
  que depende del rango, y llega con un ticket firmado para que el navegador no pueda inventársela.
  La trainer card de las pantallas de cuenta muestra siempre a Mew, Jirachi y Victini, y cada uno
  puede salir shiny con la misma probabilidad del rango (la de BASIC si aún no hay sesión).
- **Equipo del día** en la landing: un equipo público que cambia cada día a la 01:00 (hora de
  Madrid, `shared/teamDay.js`). Se sortea entre los equipos públicos con menos probabilidad para los
  que ya han salido más veces (nunca cero), y la elección del día queda guardada en la base de datos.
  Mientras carga se ve un skeleton; sin equipos públicos la sección no aparece.
- **Cuentas** con verificación por email, inicio de sesión en dos pasos (código de 6 dígitos por
  email) y dispositivos de confianza, o con **Google o Discord** (OAuth 2.0, sin código: el
  proveedor ya verifica la identidad); **rangos**, **foro** con moderación, propuestas de sets y un
  panel de administración.
- **Inglés y español**, con el idioma en la URL (`/en/…`, `/es/…`) y un enlace en el pie para pasar
  a la misma página en el otro idioma. Los correos van en el idioma de
  la cuenta y los nombres de Pokémon, movimientos, objetos y habilidades salen en el idioma elegido
  (nombres oficiales de PokéAPI), aunque la exportación a Showdown siempre va en inglés.

### Rangos

Se asignan a mano (un admin desde el panel, o un script de consola) y cada uno hereda los permisos
del anterior.

| Rango | Equipos guardados | Qué añade |
| --- | --- | --- |
| Basic | 3 | Rango por defecto: planificador, generador, foro y panel. |
| Premium | 3 | Solo cosmético (un agradecimiento): aspecto del perfil y el triple de probabilidad de shiny. Sin estadísticas avanzadas. |
| Contributor | 20 | Estadísticas avanzadas y propuestas de sets. |
| Moderator | 50 | Moderación del foro. |
| Admin | Sin límite | Usuarios, rangos, sets, propuestas, apelaciones y estadísticas del sistema. |

## Stack

| Parte | Tecnología |
| --- | --- |
| Frontend | React 19, React Router 7, Vite 7. CSS propio, sin framework de estilos. |
| Backend | Node.js 24, Express 5, Zod 4 (validación), argon2 (contraseñas), Nodemailer (correo), resvg (imágenes de equipos). |
| Base de datos | PostgreSQL con Prisma ORM 7 (`@prisma/adapter-pg`): Neon en producción, PostgreSQL 17 en Docker. Prisma se mantiene en la versión 7: la 8 rompe `migrate dev`. |
| Caché | Redis para los contadores de rate limit y de emails y para el equipo del día: Upstash en producción, Redis 8 en Docker. Opcional en local (sin él, todo eso vive en memoria). |
| Diseño | Tema claro y oscuro con tokens CSS generados desde una única paleta compartida. Fuentes autoalojadas: Schibsted Grotesk (títulos), Geist (texto) y Geist Mono (etiquetas y números). Animaciones con GSAP. |
| Tests | `node:test` en el backend (contra una base de datos real), Vitest + Testing Library + jsdom en el frontend. |
| Producción | Vercel (web estática y la API como Vercel Function, región `fra1`, cron diario de limpieza), Neon (PostgreSQL), Upstash (Redis), Brevo (SMTP) y Cloudflare (DNS y Turnstile). Hay además una alternativa autoalojada con Docker Compose: Caddy (HTTPS con Let's Encrypt), nginx, API, PostgreSQL, Redis y copias de seguridad diarias. |
| Servicios externos | PokéAPI (datos e imágenes de Pokémon, que se cargan en vivo y nunca se guardan en el repo), datos de Pokémon Showdown y de Smogon (vía el proyecto pkmn), Cloudflare Turnstile (anti-bots), un proveedor SMTP (Brevo, con un segundo proveedor de respaldo opcional). |

## Desarrollo y tests (resumen)

El proyecto se desarrolla con Node.js 24 y Docker, que levanta PostgreSQL y Mailpit (un buzón de
correo de pruebas). Cada parte usa ficheros de variables de entorno propios que no se versionan. La
base de datos se crea con las migraciones de Prisma y se llena con scripts de importación (ver [Datos](#datos)).

Antes de cada commit, un *hook* de git versionado (`scripts/git-hooks/pre-commit`, que se activa con
`npm run hooks:install`) pasa [gitleaks](https://github.com/gitleaks/gitleaks) por los cambios y para
el commit si encuentra una clave o un token; si gitleaks no está instalado, también lo para y explica
cómo instalarlo. Los valores inventados de los tests están permitidos uno a uno en `.gitleaks.toml`.

Los tests del backend usan una base de datos dedicada (`*_test`), que se vacía en cada ejecución, y
un buzón de correo en memoria; nunca llaman a Turnstile. Los del frontend cubren componentes,
páginas y las reglas compartidas.

`npm run lighthouse` pasa Lighthouse en modo móvil por las páginas principales en los dos idiomas y
resume las puntuaciones de Performance, Accessibility, Best Practices y SEO de cada una; el objetivo
es 90 o más en todas. Contra producción deja una pausa entre páginas y, si el firewall de Vercel
responde con un 403, para y lo dice.

Los correos se revisan sin enviar nada a nadie: `email:preview` escribe el HTML y el texto plano de
cada plantilla en una carpeta local para abrirlos en el navegador, y `email:send-test` manda las 16
plantillas, en cada idioma, a Mailpit para verlas en un cliente de correo real. Este último usa su propio transporte
SMTP y se niega a enviar a cualquier servidor que no sea `localhost`.

## Datos

Los datos de Pokémon no se escriben a mano: se importan con scripts que se pueden repetir sin
duplicar nada.

| Script | Qué hace |
| --- | --- |
| `data:formats` | Carga generaciones, rulesets, modalidades, metajuegos, regulaciones, reglas de equipo, banlists y cláusulas a partir de un catálogo propio y de las definiciones de formatos de Showdown. Va primero: los metajuegos deciden qué sets se descargan. |
| `data:import` | Importa el catálogo de Pokémon (PokéAPI), sus formas Mega y Primal, evoluciones y tiers (Showdown) y los sets recomendados de Smogon. Después ejecuta también los scripts de movimientos, learnsets, habilidades e IVs de evento. No toca los sets editados o creados desde el panel. |
| `data:moves` | Todos los movimientos de Showdown, para que el editor de sets ofrezca también los que ningún set de Smogon usa. |
| `data:learnsets` | Learnsets, habilidades y objetos por generación, eventos de los Pokémon que solo se obtienen por evento y el objeto que necesita cada forma que lo requiere. |
| `data:abilities` | Asigna habilidad a los sets de Smogon que no la indican (la única posible, la más usada o la primera) y anota cómo se dedujo. |
| `data:event-ivs` | Ajusta los IVs de los sets que deben venir de un evento y calcula si el set obliga a que el Pokémon sea shiny o a que no lo sea. |
| `data:names` | Nombres de Pokémon, formas, movimientos, objetos y habilidades en los otros idiomas de la web, desde PokéAPI. Guarda las respuestas en una caché local para no repetir peticiones, espera entre consultas y reintenta las que fallan. |
| `data:disposable` | Actualiza la lista de dominios de correo desechables que el registro rechaza. |
| `user:role` | Cambia el rango de un usuario (la única forma de crear el primer admin). |
| `forum:seed` | Publica los temas fijados de "Getting Started" del foro. |
| `teams:rescore` | Recalcula el Team Score de todas las versiones guardadas tras un cambio en el análisis. |
| `teams:import` | Copia los equipos guardados de un usuario de una base de datos a otra (p. ej. de desarrollo a producción). El dueño se busca por username, solo inserta y no repite los equipos que ya existen. |
| `og-image` | Regenera la imagen de vista previa de los enlaces con la paleta del tema claro. |
| `email:preview` | Genera el HTML y el texto plano de los 16 correos en cada idioma, con datos de ejemplo, para verlos en el navegador. |
| `email:send-test` | Envía los 16 correos en cada idioma a un Mailpit local (solo `localhost`), con el idioma y el nombre de la plantilla delante del asunto. |

**Idiomas.** Los textos de la web y de los correos están en un archivo por idioma
(`shared/locales/en.json` y `es.json`), organizados por página o sección. Cada idioma se descarga
solo si se usa, y el backend responde a los errores con códigos que el frontend traduce. El idioma
de cada página es el de su URL; una dirección sin idioma (la raíz o un enlace antiguo) recibe del
servidor un 302 al idioma del visitante: el de su última visita (cookie); si no, el primero de los
idiomas de su navegador que tenga la web; si no, el de su país, y si no, inglés. Para
añadir un idioma basta con crear su archivo con las mismas claves (un test lo comprueba) y ejecutar
`data:names` para los nombres de Pokémon.

**Colores.** La paleta de los dos temas se escribe en un único sitio; de ahí salen los tokens CSS,
las imágenes de los equipos compartidos y la vista previa de los enlaces. Un test falla si los
tokens y la paleta no coinciden.

## Estructura de carpetas

Resumen de la organización del código (privado):

```
.
├── api/index.js            entrada de la Vercel Function: exporta la app de Express
├── vercel.json             build, rewrites, cabeceras de seguridad (CSP) y cron de Vercel
├── backend/                API (Express)
│   ├── src/
│   │   ├── app.js          monta middlewares y routers bajo /api
│   │   ├── server.js       arranque, limpieza periódica y apagado (fuera de Vercel)
│   │   ├── config.js       configuración a partir de las variables de entorno
│   │   ├── auth/           registro, login en dos pasos, Google/Discord, sesiones, dispositivos, contraseñas, cambio de email, borrado de cuenta
│   │   ├── teams/          equipos, versiones, estadísticas, tiradas de shiny
│   │   ├── generator/      Generate Team en worker threads
│   │   ├── formats/        configuración de cada formato y pool legal
│   │   ├── pokemon/        catálogo, sets, sets propios, importación desde Showdown
│   │   ├── share/          vistas previas Open Graph e imagen PNG de los equipos públicos
│   │   ├── forum/, moderation/, contributions/, users/, admin/
│   │   ├── middleware/     sesión, roles, origen, modo mantenimiento, errores
│   │   └── lib/            correo, límites, contadores, Redis, limpieza, pool de workers…
│   ├── prisma/             esquema, migraciones y datos semilla
│   ├── scripts/            importación de datos y utilidades de consola
│   ├── test/               tests de la API
│   └── assets/fonts/       fuentes (OFL) para dibujar las imágenes de los equipos
├── frontend/               SPA (React + Vite)
│   └── src/
│       ├── pages/          landing, autenticación, Support, legal, mantenimiento
│       ├── create/         Create Team y edición de equipos
│       ├── generate/       Generate Team
│       ├── teams/          páginas de equipos, comparación, equipos públicos
│       ├── panel/          panel del usuario, moderación y administración
│       ├── forum/, users/, formats/
│       ├── components/     componentes compartidos
│       ├── lib/            cliente de la API y utilidades
│       └── styles/         tokens y estilos globales
├── scripts/git-hooks/      pre-commit: gitleaks antes de cada commit (npm run hooks:install)
├── shared/                 reglas del juego comunes a frontend y backend
│   ├── rules/              validación de equipos y sets, banlists, cláusulas, validadores especiales
│   ├── analysis.js         análisis y Team Score
│   ├── generator.js        algoritmo de Generate Team
│   ├── showdown.js         exportar e importar texto de Showdown
│   └── formes.js, typechart.js, abilities.js, compare.js, insights.js, sets.js, team.js…
└── configuración de Docker Compose, Caddy y copias de seguridad (alternativa autoalojada)
```

## Arquitectura

Producción (Vercel):

```
Navegador ──HTTPS──> Vercel ──/*──────────> sitio estático (frontend/dist)
                            ├─/:lang/teams/:id─> Vercel Function: la página con la vista previa del equipo
                            ├─sin idioma─> Vercel Function: 302 a /en/… o /es/…
                            └─/api/*─────> Vercel Function (Express) ──> Neon (PostgreSQL)
                                              │                     ├──> Upstash (Redis: rate limits, equipo del día)
                                              │                     └──> Brevo (SMTP)
                                              └─ worker threads (Generate Team)
Vercel Cron (diario) ──> GET /api/cron/cleanup
```

Alternativa autoalojada (Docker Compose):

```
Navegador ──HTTPS──> Caddy ──> nginx ──/api──> API (Express) ──> PostgreSQL
                                 │                 │  └──────────> Redis (rate limits, equipo del día)
                                 └─ sitio estático  └─ worker threads (Generate Team)
```

**Frontend.** Una SPA en React servida como estáticos. Habla con la API por `/api` en el mismo
origen, así la cookie de sesión es de primera parte. Las páginas se cargan bajo demanda. La build
escribe una copia del HTML por idioma y por página pública con su idioma, título, descripción,
`canonical`, `hreflang` y Open Graph ya en el HTML, y la precarga del archivo de textos de su idioma,
del código de la página y de las fuentes principales; genera también `robots.txt` y `sitemap.xml`. Las
imágenes de los Pokémon se piden a PokéAPI desde el navegador. La landing guarda el equipo del día
en `localStorage` (`sp-featured-team`) junto con su día, para mostrarlo al instante si se vuelve el
mismo día mientras lo pide otra vez a la API.

**Backend.** Una API REST en Express, organizada por dominios (`auth`, `teams`, `generator`…), cada
uno con su router. Toda entrada se valida con Zod, y los errores salen como JSON desde un único
manejador. La sesión es una cookie `httpOnly` con un token aleatorio del que solo se guarda el hash;
el login pide además un código por email salvo en un dispositivo de confianza, o el de una app de
autenticación (o un código de recuperación) si la cuenta tiene la verificación en dos pasos. "Continue with Google
/ Discord" usa el flujo OAuth 2.0 con `fetch` (sin Passport), con un `state` en cookie y PKCE, y
crea la misma sesión; solo vincula una cuenta existente si el proveedor ha verificado su email y su
dueño confirma con un código enviado a esa cuenta. Hay límites de
peticiones por IP y por usuario, comprobación de origen, modo mantenimiento y las mismas cabeceras
de seguridad en la web y en la API (CSP, HSTS, `Permissions-Policy`, `Cross-Origin-Opener-Policy`).

**Shared.** Las reglas del juego están en JavaScript puro, sin dependencias: tabla de tipos por
generación, validación de equipos y sets, análisis, generador, import/export de Showdown y formas.
El frontend las usa para responder al instante mientras se construye un equipo, y el backend
**vuelve a validarlo todo antes de guardar**: nunca se fía del resultado del navegador. La
referencia de qué es legal es siempre el validador de Showdown.

**Base de datos.** PostgreSQL con Prisma 7 y migraciones versionadas. Los grandes bloques del
esquema son:

- Usuarios y seguridad: `User`, `OAuthAccount`, `Session`, `PendingRegistration`, `EmailCode`, `TrustedDevice`,
  `PasswordReset`, `EmailChange`, `EmailChangeUndo`, `RoleChange`, `SecurityEvent` (registro de seguridad, 90 días),
  y para la verificación en dos pasos (en desarrollo) `RecoveryCode`, `TwoFactorChallenge` y `TwoFactorRecovery`.
- Catálogo: `Pokemon`, `PokemonTier`, `Move`, `Item`, `Ability`, `Learnset`, `PokemonSet`,
  `SetProposal`.
- Formatos: `Generation`, `GameRuleset`, `BattleFormat`, `Metagame`, `Regulation`, `FormatRules`,
  `FormatRestriction`, `Clause`, `MetagameClause`.
- Equipos: `Team`, `TeamVersion`, `TeamPokemon` (cada versión guarda su propia copia de los sets),
  `UsedShinyTicket` y `DailyTeam` (el equipo del día elegido para cada fecha).
- Foro: `ForumCategory`, `ForumTopic`, `ForumPost`, `ForumLike`, `ForumReport`, `ForumRestriction`,
  `ForumAppeal`.

**Workers y tareas en segundo plano.**

- *Generate Team* se ejecuta en worker threads: un equipo de un formato grande cuesta medio segundo
  de CPU, que en el hilo principal bloquearía al resto de peticiones. Si la cola se llena, la API
  responde 503.
- La *limpieza* se ejecuta una vez al día en Vercel (Vercel Cron llama a `GET /api/cron/cleanup`) y
  cada hora dentro de la API en la versión autoalojada: borra sesiones, códigos, enlaces, tickets,
  segundos pasos de login y recuperaciones de la 2FA caducados, y las activaciones de la 2FA sin
  confirmar a los 15 minutos, y aplica los plazos de conservación de la política de privacidad (registros sin
  confirmar, mensajes eliminados, propuestas decididas, registros de moderación).
- Los emails se envían en segundo plano (en Vercel, con `waitUntil`), para que la respuesta no
  dependa del proveedor de correo.

## Despliegue

### Vercel + Neon (producción)

Un solo proyecto de Vercel: la web compilada se sirve como estática y todo `/api/*` va a una
función que exporta la app de Express. Así web y API comparten dominio y las cookies de sesión son
de primera parte. La base de datos es PostgreSQL en Neon y los contadores de rate limit y de emails
van a Redis (Upstash), porque en serverless cada instancia tiene su propia memoria. El equipo del
día también: `GET /api/teams/featured` responde `{ day, team }` con el equipo guardado para ese día
en la tabla `DailyTeam`, guarda una copia en Redis hasta la próxima 01:00 de Madrid y la CDN de
Vercel cachea la respuesta 5 minutos (`s-maxage=300`), nunca más allá de la 01:00. Es una de las
pocas respuestas de la API que se pueden cachear: las demás salen con `Cache-Control: no-store`, y
solo dicen `public` las que son iguales para todos (formatos, nombres de Pokémon, el equipo del día y
la imagen de un equipo público). Los errores nunca se cachean.

- **Neon** da dos conexiones: la *pooled*, que usa la aplicación, y la *directa*, que usa la CLI de
  Prisma para las migraciones. Las migraciones y la carga de datos se lanzan aparte, antes de
  desplegar código que traiga migraciones nuevas (las que solo añaden columnas con valor por
  defecto, antes del push).
- **Limpieza:** Vercel Cron llama una vez al día a `GET /api/cron/cleanup` con un secreto propio
  (en producción, de 32 caracteres o más; si es más corto, la API no arranca).
- **IP real:** Vercel reescribe `X-Forwarded-For` con la IP del visitante, que es la que usan los
  límites de peticiones.
- **Variables de entorno** (solo nombres; los valores se configuran en Vercel y nunca se versionan):
  `DATABASE_URL`, `NODE_ENV`, `CLIENT_ORIGIN`, `PUBLIC_URL`, `TRUST_PROXY`, `CODE_SECRET`,
  `TOTP_ENCRYPTION_KEY`, `CRON_SECRET`, `REDIS_URL`, `SMTP_URL`, `SMTP_URL_FALLBACK` (opcional), `MAIL_FROM`,
  `MAIL_DAILY_LIMIT` (opcional), `TURNSTILE_SECRET_KEY`, `GOOGLE_CLIENT_ID`, `GOOGLE_CLIENT_SECRET`,
  `DISCORD_CLIENT_ID` y `DISCORD_CLIENT_SECRET` (opcionales: sin ellas no sale ese botón) y, para el
  build del frontend,
  `VITE_TURNSTILE_SITE_KEY`, `VITE_PUBLIC_URL` y, si se quiere analítica, `VITE_GA_ID` (Google
  Analytics 4, solo tras aceptar las cookies). `DIRECT_URL` solo se usa para las migraciones.
- **Dominio y correo:** el DNS del dominio está en Cloudflare y el dominio está verificado en Brevo
  (SPF y DKIM) para enviar desde una dirección propia.
- **Idioma en la URL:** las páginas con prefijo (`/en/…`, `/es/…`) salen del sitio estático, cada
  una con la copia del HTML de su idioma y página; el resto de direcciones que no son archivos ni `/api` van a la función, que las redirige al idioma
  del visitante, así que los enlaces antiguos sin prefijo siguen funcionando.
- **Vista previa al compartir:** `/en/teams/:id` y `/es/teams/:id` se reescriben hacia la misma
  función, que sirve la copia de la página compilada del idioma de la dirección (con su `lang`) con
  el título, la descripción y las etiquetas Open Graph del equipo público (nombre, formato, Pokémon e
  imagen PNG) en ese idioma. Los equipos privados o inexistentes reciben la vista previa genérica en
  ese idioma.

### Docker Compose (autoalojado)

Existe también una pila completa para un servidor propio: Caddy (único servicio con puertos
abiertos, HTTPS automático con Let's Encrypt y HSTS), nginx (estáticos, proxy de `/api` y vistas
previas de los equipos), la API, PostgreSQL, Redis y un servicio de copias de seguridad diarias con
`pg_dump`. La API aplica las migraciones pendientes al arrancar.

En ambos despliegues, el modo mantenimiento hace que la API responda 503 y la web muestre la página
de mantenimiento.
