---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-p2"
base: "main@ccc234e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-10T15:52:30Z"
finished_at: "2026-11-10T16:09:55Z"
status: "reported"
commits:
  - "c667bcd feat(P2): serve the kanban board from the orchestrator origin"
decisions:
  - "2026-11-10-bond-app-la-pasada-periodica-termina-runs-con-el-contenedor-muerto-n-1"
  - "2026-11-10-bond-app-forma-de-servir-el-tablero-inyeccion-del-token-csp-con-nonce-endpoint-de-rebuild"
---

## Request

**2026-11-10T15:52:30Z**

Use the plan-execute skill to implement only P2 (tablero web) of the plan at /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md (hub bond-hub, revision a0f132e). The plan lives in the hub, outside this worktree: treat it as read-only and report progress in your answer. P1 (the orchestrator) is already on main: read AGENTS.md, src/ and tests/ first and reuse its API, SSE and test setup. Do things in this order. (1) First, P1 debt N-1: the periodic sweep in src/core/orchestrator.ts must terminate as failed with reason container_error any active run (running, verifying, blocked) not in startingRuns or inFlightTerminations whose container is not Up on two consecutive sweeps, through the existing terminateRun path; add a unit test with the fake DockerClient that fails without the change. Do not change the P1 API contract. (2) Then the board, following decision D17: plain HTML plus TypeScript with no framework and no heavy build, served by the orchestrator itself on its own localhost origin; no CORS for the board; the token (D13) reaches only the board's own page and is never readable from another origin; keep the loopback Host check. Columns Backlog, Ready, Running, Verifying, PR Ready, Failed and Blocked; drag a ticket from Ready to Running to start its run with a confirmation; a Ready ticket never starts on its own (criterion 1); live cards via SSE with automatic reconnection (criteria 2 and 4); Attach shows the herdr --remote command using the key file path from the API (D15), never the key itself (criterion 3); settings shows which agents have a credential and lets the user add or replace one through the existing credentials API, without any real subscription login flow (criterion 6; P-D7 is still open); a Rebuild button that rebuilds the runner image without touching credentials (criterion 7). Add npm run test:ui covering criteria 1 to 4 with no browser download if possible (e.g. node:test against the served page and the API). Limits: no paid runs or subscription logins, do not decide P-D7 or P-D9, no P3 work (commit, push or PR delivery), tests never touch ~/.bond-app or github.com and leave no Docker containers or networks behind. Acceptance follows the stop rule D16. If npm run typecheck && npm test && npm run test:integration && npm run test:ui all pass, I authorize one commit on this branch with the git-conventional-commit skill (trailers with real decision ids); no push, no PR, no other phase. Wait for every command before ending the turn; leave nothing running in the background. End with a report: what changed, checks and results, criteria 1-7 met or pending (and why), risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p2 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe P2 — completado

**Commit único:** `c667bcd` en `plan/bond-app-p2` (`feat(P2): serve the kanban board from the orchestrator origin`), con trailers `Agent: pi/kevin` y `Decision:` hacia las dos decisiones registradas. Sin push, sin PR.

## Comprobaciones (D16)

| Check | Resultado |
|---|---|
| `npm run typecheck` | ✅ (servidor + `tsconfig.board.json` del cliente) |
| `npm test` | ✅ 41/41 (incluye 3 nuevos de barrido N-1) |
| `npm run test:integration` | ✅ 17 pass, 2 skipped (los de pago/login, esperados) |
| `npm run test:ui` | ✅ 7/7, sin descarga de navegador |

Sin contenedores/redites `bond-app` residuales; nada tocó `~/.bond-app` (el `token` que existe ahí es resto de la sesión P1 ya conocido, anterior a esta sesión — su limpieza sigue pendiente de ti). Prueba de humo real: servidor arrancado con `BOND_APP_DATA_DIR` temporal → `/` 200 con token inyectado, `/board.js`/`/board.css` 200, API sin token 401.

## Deuda N-1 (primero, como pediste)

`reconcile` periódico cuenta *strikes*: run activo (`running`/`verifying`/`blocked`) fuera de `startingRuns`/`inFlightTerminations` cuyo contenedor no está `Up` en **dos pasadas consecutivas** → `failed` + `container_error` por `terminateRun` (teardown, actualización condicional y evento incluidos). Un `Up` reinicia. Test unitario con `DockerClient` fake que falla sin el cambio (verificado por inversa). API P1 intacta.

## Tablero (D17)

- **Servido por el orquestador en su origen**: `GET /`, `/board.js`, `/board.css`, HTML plano + TS con sintaxis borrable vía `stripTypeScriptTypes` (sin build). Tras el chequeo de Host loopback, antes de la barrera de token; sin cabeceras CORS, con `CORP: same-origin`, `X-Frame-Options: DENY` y CSP con nonce por petición. El token solo aparece en el inline script de la propia página (decisión registrada como *proposed*: «forma de servir el tablero» — revísala con `/accept` si te vale).
- **Criterios**:
  1. Soltar Ready→Running pregunta `confirm()` y es el **único** camino a `/start` (el test lo comprueba en el fuente: un solo call site, sin intervalos/timeouts que arranquen); un run en Ready nunca se mueve solo.
  2. Tarjetas con repo, rama, tiempo, coste y paso vía API + SSE (`run.state_changed`, `run.cost_updated`).
  3. Attach muestra `herdr --remote ssh://… -i <ruta>` construida con `private_key_path` del endpoint `/ssh`; ni API, ni cliente ni página manejan bytes de la clave (D15).
  4. `EventSource` con reconexión automática + resync en cada `open`; el lado servidor sigue emitiendo tras un corte (probado cortando y reabriendo el stream).
  5. (extra) columnas completas del plan, clock por tarjeta, filtro por estado.
  6. Ajustes: agentes con credencial activa/sustituida vía `PUT /settings/credentials/:agent`; el login por suscripción sigue sin implementarse — **P-D7 sigue abierto**, nada de logins ni runs de pago.
  7. Botón Rebuild → nuevo `POST /api/v1/system/rebuild` (única adición a la API, tras la barrera de token): `docker build` del contexto del runner, guardado contra reentrancia, sin tocar credenciales (`credentials_touched: false`).

## Desviaciones / notas

- El plan se quedó en el hub y es de solo lectura para esta sesión, así que el progreso va aquí (como indicaste) en vez de `docs/plans/` del repo.
- `disableExperimentalWarning` de `stripTypeScriptTypes` no está en los `@types/node` fijados; se pasa con un cast mínimo y comentario.
- Registro 2 decisiones: N-1 (*accepted*, con tu encoded approval del encargo) y la forma de servir el tablero (*proposed*, tuya es aceptarla).

**Siguiente paso recomendado:** revisar/aceptar la decisión propuesta y hacer review local de `c667bcd`; cuando cierre P2, enlazar en la ficha de bond-hub los commits base `ccc234e` y `c667bcd`. Respuesta corta para continuar: «revisa la decisión del tablero» o «parar».
