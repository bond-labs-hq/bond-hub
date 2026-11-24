---
name: "2026-11-24-bond-app-codex-copilot"
description: "codex y copilot como agentes de los runs de bond-app, con login propio desde Ajustes, arranque desatendido y prueba real"
created_at: "2026-11-24T09:20:00Z"
has_completed_all_phases: false
last_implementation_at: null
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
| P1 | implemented | passed | pending | logins reales de copilot y codex; copias en paralelo; rotación medida (ver Evidencia) |
| P2 | pending | not_run | pending | none yet |
| P3 | pending | not_run | pending | none yet |

## Siguiente paso

Revisión de P1 y, después, P2.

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
