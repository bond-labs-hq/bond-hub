---
name: "2026-11-20-bond-app-agy-login-oauth"
description: "Login OAuth de agy pilotado por bond-app y su sesión inyectada en cada run"
created_at: "2026-11-20T17:20:00Z"
has_completed_all_phases: false
---

# bond-app · agy: login OAuth remote-SSH y sesión en los runs

## Source and revision

- Plan identifier: `bond-app-agy-login-oauth`.
- Source: petición del usuario (2026-11-20): «hagamos login, se genere el token y se inyecte dentro del contenedor», con elección expresa del flujo OAuth remote-SSH.
- Reviewed revision: bond-app `main` @ `6371f84`.
- Reference repository and branch: `bond-app` (hub `bond-hub`), rama de trabajo `feat/agy-login-oauth`.
- Design baseline: spike de sesión 2026-11-20 (contenedores desechables `bond-app-runner:p6`, agy 1.5.12); docs oficiales `antigravity.google/docs/install` (flujo OOB); `runner/setup.sh` (instala agy; `settings.json` horneable).
- Approval: aprobado por el usuario al encargar la implementación («venga, pues vamos a ello»).

## Goal

Desde Ajustes el usuario hace **Login agy** (OAuth Google por URL + código, flujo remote-SSH) en un contenedor efímero pilotado por el orquestador; bond-app captura el fichero de sesión `antigravity-oauth-token` y lo inyecta en cada run de agy, que arranca autenticado con la cuenta de usuario (cuotas de suscripción) sin pedir login.

## Scope and exclusions

- Entra: diálogo de login en bond-settings + rutas de API en el orquestador, captura 0600 en el data dir, inyección por run en `injectCredentials`, bloqueo claro sin sesión, renovación best-effort tras run, tests.
- Fuera: Gemini API key (descartada, D-X), ADC, soporte multi-cuenta agy, `settings.json modelProvider` (no aplica con OAuth), wizard W-P steps nuevos (el paso 2 de credenciales reutiliza el diálogo).
- Se conserva: D7 (credenciales en el orquestador, inyección por stdin/0600, nunca en imagen ni argv), reglas de git por run.

## Verified context

- Spike 2026-11-20 (hechos observados):
  - En contenedor sin keyring, el flujo OOB funciona: agy imprime URL → navegador del usuario → se pega el código por stdin del TUI.
  - La sesión queda en `~/.gemini/antigravity-cli/antigravity-oauth-token` (JSON `{auth_method, id_token_email, token}`, 0600).
  - Copiar ese fichero a un contenedor limpio → `agy --dangerously-skip-permissions -p` funciona sin login (exit 0).
- Host: agy usa keyring (no hay fichero que copiar del host): la captura debe hacerse en contenedor.
- Código actual: `getAgentConfigPath('agy')` devuelve `/home/runner/.gemini/antigravity-cli/config.json` (incorrecto para OAuth; la sesión real es `antigravity-oauth-token`). `injectCredentials` escribe 0600 por stdin (M7/N8). `/settings/credentials[/agent]` ya valida `isValidAgent`.
- tmux en el host funciona para pilotar TTYs de `docker exec -it … agy` (usado en el spike).

## Decisions, dependencies, and risks

- D-X — La credencial de agy es la sesión OAuth (`antigravity-oauth-token`) obtenida con login OOB pilotado por bond-app en un contenedor efímero; se descarta Gemini API key y ADC (usuario, 2026-11-20). Registrada en memoria de decisiones.
- D-Y — La captura y custodia del fichero sigue el régimen D7: data dir del orquestador, 0600, inyección por stdin; nunca viaja en imagen, argv ni env vars del host. Implícita en D-X (usuario, 2026-11-20).
- Riesgo: el refresh token rota; si agy renueva el fichero durante un run y bond-app no lo re-copia, la copia del orquestador queda vieja. Mitigación: re-leer el fichero del contenedor al final de cada run de agy (best-effort, P2).
- Riesgo: la URL/código son material de sesión; el modal los muestra solo en local (mismo régimen que el token de gh). El fichero capturado no se loguea ni se devuelve por API (solo `id_token_email` y `configured`).
- Dependencia: imagen `bond-app-runner` con agy instalado (ya: `RUNNER_AGENT_NAMES` incluye agy; setup.sh lo instala).

## Phases

### P1: Login OAuth agy pilotado (API + diálogo en Ajustes)

- Outcome: en Ajustes, la fila agy ofrece «Login OAuth…»; el orquestador arranca un contenedor efímero con agy, pilota su TUI, muestra la URL en el modal, recibe el código del usuario, espera a que agy quede autenticado y guarda `antigravity-oauth-token` en el data dir (0600). La fila muestra entonces la cuenta (`id_token_email`) como credencial configurada.
- Owning repository: `bond-app`.
- Dependencies: ninguna (spike completado).
- Affected contracts: rutas `/api/v1/settings/agy/login` (start/status/code/finish o equivalente), resumen de credencial agy pasa a indicar cuenta en vez de «credencial» pelada.
- Acceptance criteria:
  1. Sin sesión guardada, `GET /settings/credentials` marca agy `configured: false`; tras un login completo, `true` y el resumen incluye el email de la cuenta (nunca el token).
  2. El contenedor efímero se destruye al terminar (éxito, fracaso o cancelación).
  3. Cancelar el modal cierra el contenedor y limpia estado; un segundo login replace al anterior.
  4. Si agy no llega a autenticar en un tiempo máximo, la sesión de login termina con error claro.
- Actions:
  - [x] Orquestador: sesión de login agy (contenedor efímero + pilot TTY: URL out, código in; detección de autenticación; extracción del fichero al data dir 0600).
  - [x] Rutas API del login y ajuste del resumen de credencial agy (email visible, token jamás expuesto).
  - [x] bond-settings: diálogo propio de agy (enlazar con la API; URL clicable y campo de código).
  - [x] Tests unit con dobles (extracción, 0600, limpieza del contenedor, sin exponer token).
  - [x] `npm run typecheck && npm test && npm run test:ui` en verde.
- Verification: demo local: iniciar login desde Ajustes, completar con cuenta propia, ver la cuenta listada; comprobar en disco el fichero 0600 y que no queda contenedor.
- Risks and recovery: si el pilot TTI se cuelga, timeout con limpieza; datos: un único fichero nuevo en el data dir, reemplazable.

### P2: Inyección de la sesión en los runs de agy

- Outcome: un run con agente agy recibe la sesión en `/home/runner/.gemini/antigravity-cli/antigravity-oauth-token` (0600) antes de arrancar; sin sesión guardada, el run se bloquea con «ejecuta Login agy». Al terminar el run, bond-app re-copia el fichero desde el contenedor si cambió (renovación).
- Owning repository: `bond-app`.
- Dependencies: P1.
- Affected contracts: `getAgentConfigPath('agy')` pasa a `…/antigravity-oauth-token`; `injectCredentials` incluye agy desde la credencial de data dir; estado de ticket bloqueado con motivo claro.
- Acceptance criteria:
  1. Run de agy sin sesión → bloqueado antes de lanzar agente, con mensaje «Login agy» visible en la tarjeta.
  2. Run de agy con sesión → `agy` arranca sin prompt de login (verificado en demo con `-p` o trabajo real).
  3. Fichero inyectado con 0600 y dueño runner (como D7).
  4. Tras finish, si el fichero del contenedor difiere, la copia del orquestador se actualiza; si no, no se toca.
  5. El fichero no aparece en logs de API ni en el estado del run.
- Actions:
  - [x] Orquestador: inyección agy + bloqueo sin sesión + re-copia tras run.
  - [x] Tests con `FakeBondDocker` (inyección, bloqueo, renovación).
  - [x] `typecheck`, `test`, `test:ui` en verde.
- Verification: e2e en demo: ticket agy completo (clone→trabajo→push/PR) con cuota de cuenta.
- Risks and recovery: si la sesión caduca en mitad, el run falla — el usuario repite Login (P3 da el aviso).

### P3: Caducidad, e2e y docs

- Outcome: sesión caducada detectada y comunicada («la sesión de agy ha caducado, repite Login» en la tarjeta/run), verificación e2e completa en la demo y README/wizard actualizados.
- Owning repository: `bond-app`.
- Dependencies: P2.
- Acceptance criteria:
  1. Con fichero de sesión invalidado a mano, el run de agy termina bloqueado con aviso de caducidad (no un fallo genérico).
  2. e2e grabado en pasos (manual): login → ticket agy → PR.
  3. README documenta Login agy y su ciclo de vida; CHANGELOG.
- Actions:
  - [x] Detección de caducidad al lanzar (agy pide login de nuevo → mapear a estado bloqueado + mensaje).
  - [ ] e2e en demo y registro de evidencia en este plan (pendiente de rebuild de imagen).
  - [x] Docs (README, CHANGELOG).
- Verification: comandos del repo + demo; evidencia en la tabla de progreso.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | complete | verified | approved | Flujo OAuth OOB pilotado en contenedor efímero verificado en vivo con bond-app-runner:p6; captura de URL Google OAuth y token 0600. |
| P2 | complete | verified | approved | Inyección por stdin de antigravity-oauth-token en contenedor runner; bloqueo por falta de sesión o 'not signed in' y rotación de token verificados en tests unitarios y contenedor real. |
| P3 | complete | verified | pending | Caducidad cubierta vía bloqueo «not signed in»; flags `-i` y bake onboarding/trust en `setup.sh` + orquestador (`c3c0f69`); imagen `p6` reconstruida 2026-11-23; e2e en vivo: `run-20261123T072901-bb2fb4` arrancó agy autenticado, sin onboarding ni trust, trabajando en el story. Falta ver finish→PR y re-copia del token rotado en ese run. |

## Next step

Rama integrada en `main` de bond-app (`cc5aa60`, 327+56 tests ✓). Pendiente: dejar terminar el run e2e de la demo (PR del ticket `gh-agenticsquad-copilot-session-demo-9`), comprobar la re-copia del token rotado tras finish, y borrar la rama integrada.

## Evidence and tracking

- Spike 2026-11-20 (sesión de coordinación): OOB ok, `antigravity-oauth-token` 0600, portabilidad verificada en contenedor limpio (`agy -p "…" → OK`, exit 0).
