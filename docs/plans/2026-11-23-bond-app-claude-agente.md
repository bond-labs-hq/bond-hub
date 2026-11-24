---
name: "2026-11-23-bond-app-claude-agente"
description: "Claude Code como agente de los runs de bond-app, con login OAuth desde Ajustes y custodia de su sesión, como agy"
created_at: "2026-11-23T18:45:26Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-23T20:05:00Z"
---

# Claude Code en los runs de bond-app, tipo agy

## Fuente y revisión

- Identificador del plan: `bond-app-claude-agente`.
- Fuente: conversación del 2026-11-23 («quiero añadir a claude también a la lista de agentes que se ejecutan en el contenedor de bond… lo ideal sería hacerlo tipo AGY») y la investigación de ese día.
- Revisión revisada: bond-app `main` (`19f6def` + cabecera de sesión sin commit), imagen `bond-app-runner:p7` con bond 1.16.7.
- Base del diseño: el login de agy (`src/core/agy-login.ts`, D-Z, D-AA), D7 (credenciales por stdin, nunca en variables de entorno), documentación oficial de Claude Code (authentication, cli-reference, permission-modes, settings-reference, devcontainer, env-vars en code.claude.com/docs/en/).
- Aprobación: «si, conviértelo en un plan por fases, y empecemos con la primera» (usuario, 2026-11-23).

## Objetivo

Un ticket puede usar `claude` como agente (y pi/agy pueden delegar en él): el usuario inicia sesión con su suscripción de Claude una vez desde Ajustes, la sesión se custodia como la de agy y llega a cada run por stdin; sin sesión, o con la sesión caducada, el run queda bloqueado con un aviso claro.

## Alcance y exclusiones

Cambia: la imagen del runner (claude con onboarding, confianza y bypass horneados), un gestor de login por agente (agy con tmux, claude con `claude auth login` por stdin), la ruta de inyección de claude, el bloqueo sin sesión y la detección de «Not logged in», la resincronización tras el run, Ajustes (login, cuenta y caducidad), el asistente y la documentación.

Se conserva: D7 (nada de credenciales en `-e` ni en argumentos), el flujo de agy, el resto de agentes.

Excluido: claves de API de la consola de Anthropic (`--console`); `claude setup-token` salvo que el spike de P1 lo haga necesario (entonces, decisión aparte sobre D7).

## Contexto verificado (2026-11-23)

- `runner/setup.sh` ya tiene `claude` en `SUPPORTED_AGENTS` y lo instala con npm (`@anthropic-ai/claude-code`, `CLAUDE_VERSION=2.1.328` en `runner/versions.env`); escribe un token de `setup-token` en `~/.claude/.credentials.json` con `refreshToken` vacío y caducidad inventada (formato no documentado).
- `src/core/orchestrator.ts:270`: la credencial de claude se inyecta en `~/.claude/config.json`, que Claude Code no usa para la sesión → hoy no funcionaría.
- En un contenedor de la imagen con claude 2.1.328: `claude auth login` imprime la URL de OAuth y espera en «Paste code here if prompted >» leyendo stdin; `claude auth status` da JSON con `loggedIn`, `authMethod`, `loginExpiresAt` y sale con 1 sin sesión.
- Primer arranque: se para en el selector de tema. Con `~/.claude.json` `{hasCompletedOnboarding: true, projects: {"<dir>": {hasTrustDialogAccepted: true}}}` (claves no documentadas) y `~/.claude/settings.json` `{theme, skipDangerousModePermissionPrompt: true, env: {DISABLE_AUTOUPDATER: "1"}}` entra directo; sin sesión muestra «Not logged in · run /login».
- Documentado: credenciales en `~/.claude/.credentials.json` (0600); el login tiene fecha de fin fija que el uso no alarga; `--dangerously-skip-permissions` se rechaza como root (los runs corren como `runner`).

## Decisiones, dependencias y riesgos

- Decisión aceptada: `docs/decisions/2026-11-23-claude-code-en-los-runs-de-bond-app-con-login-oauth-propio-tipo-agy.md`.
- Riesgo principal (lo cierra P1): no está documentado si una copia de `.credentials.json` vale en otro contenedor ni si dos runs que renuevan la sesión a la vez se invalidan. Si falla, se replantea con `setup-token` (un año, solo inferencia) y una decisión sobre D7 antes de P2.
- Riesgo: claves de `~/.claude.json` no documentadas pueden cambiar entre versiones → la versión de claude va fijada en la imagen y el spike lo comprueba con esa versión.
- Riesgo: caducidad fija del login → Ajustes muestra la fecha y avisa; el run bloquea con mensaje claro.
- Coste: usa la suscripción del usuario; el spike de P1 hace llamadas mínimas con su permiso.

## Fases

### P1: Spike con un login real

- Resultado: evidencia de que una sesión obtenida con `claude auth login` en un contenedor efímero, copiada como fichero 0600 a otros contenedores, funciona en ellos y en paralelo, y de qué cambia en el fichero tras usarla.
- Repositorio: ninguno (solo evidencia); dependencias: ninguna.
- Criterios de aceptación:
  - Login completado en un contenedor desechable con el código pegado por el usuario (sin tmux, código por stdin).
  - La misma copia de `.credentials.json` da `loggedIn: true` y responde a un prompt mínimo en dos contenedores nuevos a la vez.
  - Se registra el formato (claves, sin valores), `loginExpiresAt` y si el fichero cambia tras usarlo.
- Acciones:
  - [x] Contenedor de login con claude 2.1.328 y `claude auth login` leyendo de un FIFO; el usuario abre la URL y pega el código.
  - [x] Copiar el fichero por stdin a dos contenedores y probar `claude auth status` y `claude -p` mínimo en paralelo; comparar el fichero antes y después.
  - [x] Forzar la renovación (expiresAt en el pasado) en una copia y probar otra copia con el mismo refreshToken.
  - [x] Segundo spike con `claude setup-token` (pedido por el usuario tras el hallazgo): login, token en fichero 0600, dos contenedores en paralelo, -p e interactiva con bypass.
  - [x] Evidencia en este plan y decisión: se adopta setup-token.
- Verificación: salidas de `claude auth status` y de los prompts; huellas sha256 del fichero antes y después (nunca su contenido).

### P2: Backend: imagen, login por agente, inyección y ciclo del run

- Resultado (rediseñada tras P1, decisión setup-token): la imagen lleva claude listo para arrancar sin preguntas y un envoltorio que lo autentica con el token; el orquestador obtiene el token con `claude setup-token`, lo custodia, lo inyecta y bloquea el run sin él.
- Repositorio: bond-app. Dependencias: P1 (decisión aceptada).
- Contratos afectados:
  - `runner/setup.sh`: claude con onboarding, confianza de `/workspace`, `/workspace/repo` y `/workspace/hub`, `skipDangerousModePermissionPrompt` y `DISABLE_AUTOUPDATER` horneados; envoltorio `claude` en el PATH delante del binario real que, si existe `~/.claude/oauth-token`, arranca claude con `CLAUDE_CODE_OAUTH_TOKEN` solo en ese proceso; fuera el truco de `.credentials.json`.
  - Login por agente: `agy-login.ts` se generaliza (driver de tmux reutilizado; claude pilota `claude setup-token`, que es un TUI); API `/api/v1/settings/<agente>/login/*`; el token se guarda 0600 en el directorio de datos con su fecha de creación (caduca al año).
  - `getAgentConfigPath('claude')` → `~/.claude/oauth-token`; bloqueo sin token («sin sesión claude: haz Login en Ajustes»); detección de token inválido o revocado durante el run.
  - Sin resincronización (el token no cambia). `GET /setup` informa de la caducidad aproximada.
- Criterios de aceptación: tests unitarios del login de claude con un driver falso (URL partida en varias líneas, código, éxito con extracción del token sin exponerlo, error, cancelación), de la inyección en `~/.claude/oauth-token`, del bloqueo sin token y del envoltorio; agy sigue igual (sus tests pasan sin cambios).
- Verificación: `npm run typecheck && npm test && npm run test:ui` en bond-app.

### P3: Ajustes, asistente y prueba de punta a punta

- Resultado: «Login con Claude…» en Ajustes y en el asistente, con la fecha de caducidad (un año desde el login) y cómo revocarlo; imagen reconstruida con claude; un ticket con claude arranca, trabaja y se ve en el panel Agentes con su icono.
- Repositorio: bond-app. Dependencias: P2.
- Criterios de aceptación: login desde la UI en la ventana real; run real con claude (con permiso del usuario); delegación de pi a claude dentro de un run; README y CHANGELOG.
- Verificación: los tres comandos; prueba manual con capturas.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | accepted | spikes 2026-11-23 (ver Evidencia): la sesión de `auth login` no sirve (rotación de refreshToken); `setup-token` sí → adoptado por el usuario |
| P2 | implemented | passed | accepted | bond-app `e779796`: typecheck ✓, `npm test` 346/346 ✓ (nuevos `claude-login.test.ts` 5/5, `runner-setup` 21/21), `npm run test:ui` 105/105 ✓; `setup.sh --agents claude` real en un contenedor de `p7`: envoltorio + horneado + `auth status` con token por fichero, sin token en el entorno |
| P3 | implemented | passed | pending | bond-app sin commit: typecheck ✓, `npm test` 347/347 ✓, `npm run test:ui` 106/106 ✓; login real desde Ajustes (credencial `setup-token`, caduca 2027-11-24); run real con claude (`run-20261124T063347-11af87`) y pi delegando en claude (`run-20261124T063403-4f7be8`) |

## Siguiente paso

Revisión de P3 por el usuario y commit en bond-app. Pendiente de decidir (fuera del plan): identidad de git en los contenedores de runs single, donde los agentes no pueden commitear (en hub sí, `hub-session.prepare`).

## Evidencia y seguimiento

Spike P1 (2026-11-23), contenedores desechables de `bond-app-runner:p7` + claude 2.1.328 (con onboarding, confianza y bypass horneados):

- `claude auth login` con el código por stdin (FIFO): «Login successful», exit 0. `claude auth status`: `loggedIn: true`, `authMethod: claude.ai`, `subscriptionType: team`, `loginExpiresAt: 2026-12-22T21:46:13Z` (≈30 días).
- `~/.claude/.credentials.json` (0600, 692 B): `{claudeAiOauth: {accessToken, refreshToken, expiresAt, refreshTokenExpiresAt, scopes[7], subscriptionType, subscriptionTypeSource, rateLimitTier, accountUuid, organizationUuid}}`. `expiresAt` del token de acceso: **8 h**. El email no está en el fichero (va en `~/.claude.json`; en las copias sale `null`).
- Copia por stdin a dos contenedores nuevos: `loggedIn: true` en ambos; `claude -p` mínimo **en paralelo** responde en los dos; el fichero no cambia (misma huella `38bf97ac…`).
- Renovación forzada (`expiresAt` en el pasado): la copia C renueva y obtiene **accessToken y refreshToken nuevos**; la copia D, con el refreshToken original ya usado por C, falla con «OAuth session expired and could not be refreshed» y Claude **vacía su fichero** (`loggedIn: false`).
- Conclusión: los refreshToken rotan y son de un solo uso. Copiar la sesión a cada run (modelo agy) solo aguanta hasta la primera renovación (≤ 8 h): el primer run que renueva invalida la copia custodiada y la de los demás runs. No sirve tal cual.
- Limpieza: `claude auth logout` en los contenedores con sesión viva; contenedores e imagen temporal borrados.

Spike `claude setup-token` (2026-11-23, pedido por el usuario):

- `claude setup-token` es un TUI (necesita terminal; dentro de `script`): imprime la URL (partida en líneas de 80 columnas) con `scope=user:inference`, acepta el código pegado y necesita el Enter aparte. Resultado: «Long-lived authentication token created… valid for 1 year», `sk-ant-oat01-…` de 108 caracteres, impreso partido en dos líneas.
- Token en `~/.claude/oauth-token` (0600) y copiado por stdin a dos contenedores nuevos; claude arrancado con `CLAUDE_CODE_OAUTH_TOKEN="$(cat ~/.claude/oauth-token)"` solo en su proceso: `auth status` → `loggedIn: true`, `authMethod: oauth_token`, `loginExpiresAt: null`; `-p` en paralelo responde en los dos; sesión interactiva con `--dangerously-skip-permissions` y primer mensaje responde sin pedir login ni confianza.
- No se crea `.credentials.json` y el fichero del token conserva su huella tras usarlo: no hay renovación ni rotación.
- Incidente: al extraer la salida, el final del token apareció en la conversación (el filtro solo tapó su primera línea). Recomendado al usuario revocar ese token en claude.ai/settings/claude-code; P3 hará un login nuevo desde la UI. Para P2: la extracción debe unir las líneas antes de tapar y no volcar nunca la salida del TUI.
- Limpieza: contenedores e imagen temporal borrados.

P2 (2026-11-23):

- `runner/setup.sh`: `install_claude` (npm + envoltorio en el sitio de `claude` en el PATH que, con `~/.claude/oauth-token`, la arranca con `CLAUDE_CODE_OAUTH_TOKEN` solo en su proceso) y `bake_claude` (onboarding, confianza en `/workspace`, `/workspace/repo` y `/workspace/hub`, `skipDangerousModePermissionPrompt`, `DISABLE_AUTOUPDATER`; se combina con el settings.json de `--config`); `CLAUDE_TOKEN` de `--credentials` pasa a `~/.claude/oauth-token`. Probado de verdad en un contenedor de `p7` como root: envuelto `/usr/local/bin/claude` → `…/claude-code/bin/claude.exe`; `auth status` → `oauth_token` con un token falso en el fichero; `docker inspect` y el entorno de `runner` sin la variable.
- `src/core/agy-login.ts`: especificación por agente (`AGY_LOGIN_SPEC`, comportamiento de siempre; `CLAUDE_LOGIN_SPEC` con `claude setup-token`, Enter aparte y `extractClaudeToken`, que une las líneas partidas antes de buscar el token). El token nunca entra en el estado ni en la API.
- Orquestador: `claudeLoginManager` (el token se guarda como credencial `claude`, proveedor `setup-token`), `getAgentConfigPath('claude')` → `~/.claude/oauth-token`, `LOGIN_REQUIRED` (bloqueo sin sesión, también en equipos de hub), `signedOutOn` (sesión inválida durante el run), claude arranca con `--dangerously-skip-permissions`. API `/api/v1/settings/(agy|claude)/login/*`. Resumen de credenciales con `expires_at` (un año).

P3 (2026-11-24):

- `bond-settings`: el diálogo de login es común (`LOGIN_TEXT` por agente; la vista `agy-login` lleva `agent`); «Login con Claude…» en Ajustes y en el paso 2 del asistente; la fila enseña «caduca el AAAA-MM-DD» (`expires_at`). Test de UI con `--print-spec`.
- Imagen `bond-app-runner:p7` reconstruida con pi, agy y claude. Encontrado y arreglado: `POST /system/rebuild` sin `agents` (lo que manda «Rebuild…» de Ajustes) construía la imagen mínima y quitaba agy/claude; ahora usa la selección del asistente.
- Login real del usuario desde la ventana: `waiting_code` → `authenticating` → `success`; credencial guardada, contenedor efímero borrado.
- Run con claude: token en `~/.claude/oauth-token` (0600) y ausente de `docker inspect`; `bond tui --agent claude -- --dangerously-skip-permissions <historia>`; claude editó el README y paró a preguntar por la identidad de git (el run pasa a Waiting); «Desbloquear» le llevó la respuesta y respondió en su segundo turno.
- Run con pi que delega en claude: `kevin` (claude-code) en `t2`; pi recogió su respuesta en `docs/revision-claude.md` y el registro del run. pi leyó como texto real la sugerencia gris de la caja de entrada de claude → la imagen hornea `promptSuggestionEnabled: false` (verificado en la imagen).
- Hallazgo fuera de alcance: en runs single no hay identidad de git en el contenedor, así que ningún agente puede commitear (bond-app commitea al entregar).
