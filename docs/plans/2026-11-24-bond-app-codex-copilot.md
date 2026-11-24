---
name: "2026-11-24-bond-app-codex-copilot"
description: "codex y copilot como agentes de los runs de bond-app, con login propio desde Ajustes, arranque desatendido y prueba real"
created_at: "2026-11-24T09:20:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-24T10:45:00Z"
---

# codex y copilot en los runs de bond-app

## Fuente y revisión

- Identificador del plan: `bond-app-codex-copilot`.
- Fuente: conversación del 2026-11-24 («vamos a configurar codex y copilot y asegurarnos de que funcionan. Quiero que eliminemos opencode y crush»).
- Revisión revisada: bond-app `main` en `f6ae374`; imagen `bond-app-runner:p7` con pi, agy, claude, codex 0.170.0 y copilot 1.0.114.
- Aprobación: elecciones del usuario del 2026-11-24 (codex con cuenta de ChatGPT; copilot con su propio login, aun con permiso `repo`).

## Objetivo

Un ticket puede usar codex o copilot como agente (y pi puede delegar en ellos): el usuario inicia sesión una vez desde Ajustes, la sesión se custodia y llega a cada run por stdin, el agente arranca sin preguntas y, sin sesión, el run queda bloqueado con un aviso claro.

## Alcance y exclusiones

Cambia: el login por agente (`agy-login.ts`, como claude), la inyección de cada credencial, el horneado de la imagen (confianza, sin autoactualizar, sin preguntas), los comandos de arranque, el bloqueo sin sesión, Ajustes y la documentación.

Se conserva: D7 (credenciales por stdin, nunca en `-e`, argumentos ni imagen), agy, claude y pi.

Excluido: clave de API de OpenAI y PAT fine-grained (descartados por el usuario); opencode y crush (eliminados, ver preliminares).

## Contexto verificado (2026-11-24)

- codex 0.170.0: `codex login --device-auth` (URL + código de un solo uso, 15 min) exige activar antes «inicio de sesión con código de dispositivo» en ChatGPT (cuentas personales: no siempre visible; workspaces: solo el admin) → **descartado**: hay que ser compatibles con cuentas personales. `codex login` (navegador) sirve sin ese ajuste: el navegador acaba en `http://127.0.0.1:1455/auth/callback?code=…&state=…`, que no llega al contenedor; el usuario pega esa dirección y se reenvía dentro con `docker exec curl` (sin publicar puertos). `--dangerously-bypass-approvals-and-sandbox` para arrancar sin preguntas.
- copilot 1.0.114: `copilot login --device-code`; sin llavero pregunta si guardar el token en claro, salvo con `storeTokenPlaintext: true` en `~/.copilot/settings.json`; guarda `authTokens` con un `gho_` en `~/.copilot/config.json` (0600). `--yolo` (o `COPILOT_ALLOW_ALL=true`, que además confía en la carpeta) para arrancar sin preguntas; `COPILOT_AUTO_UPDATE=false` / `--no-auto-update`.
- Dentro de los runs `gh` no tiene sesión: el token de GitHub de Ajustes solo sirve para clonar.

## Decisiones, dependencias y riesgos

- Decisiones aceptadas: `docs/decisions/2026-11-24-codex-y-copilot-en-los-runs-con-login-propio-desde-ajustes-tipo-claude.md` y `docs/decisions/2026-11-24-copilot-con-el-token-de-su-propio-login-aunque-lleve-permiso-repo.md`.
- Riesgo aceptado: el token de copilot lleva `repo`; un agente del run puede leerlo.
- Riesgo (P1, medido): codex rota el refresh token al renovar, pero el anterior sigue valiendo (al menos en minutos); si OpenAI empezase a detectar reutilización, los runs darían «sesión inválida» y bastaría con volver a hacer login. Mitigación en P2: detectar la sesión inválida y bloquear el run con un aviso claro.
- Coste: las pruebas usan la suscripción del usuario con prompts mínimos.

## Preliminares (hechos fuera de las fases, 2026-11-24)

- Fuera opencode y crush de los agentes de bond-app (`SUPPORTED_AGENTS`, tablero, Ajustes, rutas de config).
- Progreso del build de la imagen en Ajustes → Imagen (`GET /api/v1/system/rebuild`).

## Fases

### P1: Spike con logins reales

- Resultado: evidencia de dónde guarda cada CLI la sesión, si una copia funciona en otros contenedores y en paralelo, y si los tokens rotan al renovarse.
- Repositorio: ninguno (solo evidencia). Dependencias: ninguna.
- Criterios de aceptación: login completado de cada uno en un contenedor desechable; la copia funciona en dos contenedores a la vez con un prompt mínimo; formato registrado (claves, nunca valores) y comportamiento tras una renovación forzada (codex).
- Verificación: salidas de los prompts, huellas sha256 de los ficheros (nunca su contenido).

### P2: Backend: login, inyección, imagen y arranque

- Resultado: `CODEX_LOGIN_SPEC` (`codex login` + reenvío del callback dentro del contenedor) y `COPILOT_LOGIN_SPEC` (`copilot login --device-code`, sin código que pegar) sobre el gestor de logins; credenciales custodiadas e inyectadas por stdin (codex `~/.codex/auth.json`, copilot `~/.copilot/config.json`); imagen con `storeTokenPlaintext`, confianza en `/workspace…` y sin autoactualizar; codex con `--dangerously-bypass-approvals-and-sandbox` y copilot con `--yolo`; bloqueo sin sesión y detección de sesión inválida.
- Repositorio: bond-app. Dependencias: P1.
- Criterios de aceptación: tests con driver falso (URL y código, éxito, error de «activa el código de dispositivo», caducidad), de la inyección, de los comandos y del bloqueo; agy y claude sin cambios.
- Verificación: `npm run typecheck && npm test && npm run test:ui`; instalación real de la imagen.

### P3: Ajustes y prueba de punta a punta

- Resultado: «Login con ChatGPT…» (enlace + «pega la dirección a la que te llevó el navegador») y «Login con Copilot…» (código de dispositivo de GitHub) en Ajustes → Agentes, con el aviso del alcance del token de copilot; un run real con cada uno y pi delegando en ellos.
- Repositorio: bond-app. Dependencias: P2.
- Criterios de aceptación: login desde la UI en la ventana real; run real con codex y con copilot; delegación de pi; README y CHANGELOG.
- Verificación: los tres comandos; prueba manual con capturas.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | accepted | logins reales de copilot y codex; copias en paralelo; rotación medida (ver Evidencia) |
| P2 | implemented | passed | accepted | bond-app sin commit: typecheck ✓, `npm test` 371/371 ✓ (nuevo `codex-copilot-login.test.ts` 6/6, `runner-setup` +3), `npm run test:ui` 106/106 ✓; build real de la imagen con codex y copilot |
| P3 | implemented | passed | pending | bond-app sin commit: typecheck ✓, `npm test` 374/374 ✓, `npm run test:ui` 107/107 ✓; logins reales desde Ajustes; runs reales con codex, copilot y pi delegando en los dos |

## Siguiente paso

Revisión de P3 y commit; reconstruir `p7` (envoltorio de codex y claude en bypass por defecto). Mejora pendiente fuera del plan: marcar la imagen como desfasada cuando cambian `setup.sh` o `versions.env`.

## Evidencia y seguimiento

Spike copilot (2026-11-24), contenedores desechables de `p7`:

- `copilot login --device-code` sin llavero se para en «Store token in plaintext config file? (y/N)»; con `{"storeTokenPlaintext": true}` en `~/.copilot/settings.json` no pregunta. Login: «Signed in successfully as jmanuelcorral».
- `~/.copilot/config.json` (0600, con comentarios `//` al principio, no es JSON estricto): `authTokens` por host y usuario con un `gho_` (el mismo en las dos entradas), `loggedInUsers`, `lastLoggedInUser`. Sin refresh token.
- Permisos del token (`X-OAuth-Scopes`): `codespace, gist, read:org, read:user, repo, write:plugin_gateway_connections`.
- Copia por stdin a dos contenedores nuevos: `copilot -p "Responde solo con la palabra OK" --yolo --no-auto-update` responde en los dos en paralelo (0,11 créditos cada uno). Tras usarlo, el token sigue igual; copilot solo añade `firstLaunchAt` al fichero.
- Limpieza: contenedores borrados. El token del spike sigue autorizado en GitHub (app Copilot CLI); se puede revocar en github.com/settings/applications.

Spike codex (2026-11-24), contenedores desechables de `p7`, cuenta ChatGPT Plus personal:

- `codex login --device-auth`: la página de ChatGPT pide activar el inicio de sesión con código de dispositivo; el usuario no encuentra el ajuste → descartado.
- `codex login` con `BROWSER=true` imprime la URL de OAuth (PKCE, `redirect_uri=http://127.0.0.1:1455/auth/callback`). El usuario autorizó, pegó la dirección final y `curl` dentro del contenedor la reenvió al servidor local de codex (302): «Logged in using ChatGPT». El `code` solo sirve con el verificador PKCE, que nunca sale del contenedor.
- `~/.codex/auth.json` (0600): `auth_mode` (`chatgpt`), `OPENAI_API_KEY` null, `tokens.{id_token, access_token, refresh_token, oauth_provenance, login_owner_id, account_id}`, `last_refresh`. El access token caduca a los 10 días.
- Copia por stdin a dos contenedores: `codex exec --skip-git-repo-check --dangerously-bypass-approvals-and-sandbox "Responde solo con la palabra OK"` responde en los dos en paralelo; el fichero no cambia.
- Cambiar `last_refresh` no fuerza la renovación; invalidar el access token sí: C renueva y recibe **refresh y access tokens nuevos** (rotación). D, con el refresh token original ya usado por C, también renueva; después C, D y el original vuelven a renovar sin error. El refresh token anterior sigue valiendo (al menos minutos después).
- Limpieza: contenedores borrados.

P2 (2026-11-24):

- `agy-login.ts`: el gestor acepta `prepare`, `extract`, `device`, `submit` y `tokenPath` por agente; el driver gana `execInContainer` (sin shell) y lee cualquier fichero. `CODEX_LOGIN_SPEC` (`env BROWSER=true codex login`; `codexCallbackUrl` solo deja pasar `http://127.0.0.1|localhost:1455/auth/callback?…` con `code` y `state`, y se reenvía con `curl` dentro del contenedor; resultado `~/.codex/auth.json`) y `COPILOT_LOGIN_SPEC` (`copilot login --device-code`, `settings.json` con `storeTokenPlaintext` antes de arrancar, estado `waiting_code` con `user_code` y `device`, sin código que enviar; resultado `~/.copilot/config.json`).
- Orquestador: `codexLoginManager` y `copilotLoginManager` (15 min), credenciales `chatgpt` y `copilot-login`, rutas `~/.codex/auth.json` y `~/.copilot/config.json` (la de codex apuntaba a `config.json`), `LOGIN_REQUIRED` y `signedOutOn` de los dos, comprobación de pantalla para todo agente con login, comandos con `--dangerously-bypass-approvals-and-sandbox` y `--yolo [-i]`. API `/api/v1/settings/(agy|claude|codex|copilot)/login/*`. El resumen de credenciales da la cuenta (email de ChatGPT del id_token, login de GitHub) sin tokens.
- `runner/setup.sh`: `bake_codex` (`check_for_update_on_startup = false` antes de las tablas, `[notice] hide_full_access_warning`, `trust_level = "trusted"` en `/workspace`, `/workspace/repo` y `/workspace/hub`; combina con lo que haya y es idempotente) y `bake_copilot` (`storeTokenPlaintext`, `trustedFolders`, `autoUpdate: false`, `banner: never`); `install_copilot` con envoltorio que exporta `COPILOT_ALLOW_ALL=true` y `COPILOT_AUTO_UPDATE=false` solo en su proceso.
- Build real (`pi,codex,copilot`, etiqueta desechable borrada): config horneada como se espera. Sin sesión, codex enseña «Sign in with ChatGPT» y copilot «Please use /login to sign in to use Copilot» (ambos detectados por `signedOutOn`). `trustedFolders` en `settings.json` no evita «Confirm folder trust»; con el envoltorio (`COPILOT_ALLOW_ALL=true`) arranca sin preguntar y en «Allow All». La imagen no lleva variables COPILOT.

P3 (2026-11-24):

- Ajustes: «Login con ChatGPT…» y «Login con Copilot…» (`LOGIN_TEXT`), el de copilot con el código en grande, «Copiar código» y aviso del permiso `repo`.
- Idea del usuario: el orquestador escucha en `127.0.0.1:1455` mientras dura el login de codex (solo `/auth/callback` con el `state` de su URL; 404 a todo lo demás), reenvía la vuelta al contenedor y responde «Listo» al navegador; el diálogo ya no pide pegar nada (`auto`), y si el puerto está ocupado vuelve a pedir la dirección.
- Logins reales: `p7` reconstruida desde la UI con el horneado de P2; codex desde Ajustes pegando la dirección (antes de la recogida automática) → sesión de jose.manuel.corral@gmail.com; copilot autorizado pero el diálogo no terminaba: `copilot login` se cierra al autorizar y su pantalla desaparece, así que no se leía «Signed in» → ahora basta el fichero del token (el token del intento se guardó desde su contenedor sin pasar por pantalla).
- Runs reales (repo de demo, sin commits ni PR): codex (`run-20261124T095553-c53904`) añadió la sección al README tras pararse en «Hooks need review» (→ `--dangerously-bypass-hook-trust`); copilot (`run-20261124T095557-455ff8`) editó el README y quedó en Waiting sin preguntas.
- pi delegando: el primer intento no arrancó («No API key found for llamaswap»): reconfigurar pi en Ajustes con la clave vacía la había borrado → `keepPiKeys` conserva la clave del mismo provider (o `none` si no había) y la del usuario se restauró. Segundo intento (`run-20261124T100118-d6e677`): `stuart` (copilot) respondió solo; `kevin` (codex) se paró en los hooks y luego pidió permiso para `cat package.json`, porque `bond-delegate` lanza los agentes sin argumentos → envoltorio de `codex` en la imagen (interactivo: hooks y aprobaciones en bypass si no vienen) y claude con `permissions.defaultMode: "bypassPermissions"`. Con eso desbloqueado, pi recogió los dos informes en `docs/revisiones.md`.
