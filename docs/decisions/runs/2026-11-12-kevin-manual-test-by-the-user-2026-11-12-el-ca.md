---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-p7"
base: "main@7d57acf"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-12T09:44:02Z"
finished_at: "2026-11-12T10:10:41Z"
status: "reported"
commits:
  - "9166619 feat(P7): core backend and state machine for five-state flow, issue registration and delivery"
  - "509ec49 feat(P7): five-column fixed-width board with card selection and deletion dialog"
  - "22d86f3 test(P7): unit, UI and integration tests, decision records and documentation"
  - "d762e39 fix(P7): detect waiting agents, recreate PR sockets on restart and re-register live runs"
  - "66fa5d6 fix(P7): place analyzing in Ready column, update board model and document state mapping"
  - "3a254ec test(P7): unit, UI and integration tests for waiting state, socket recreation and preview"
  - "0a7f35d fix(P7): detect waiting agents on turn completion, add Terminado card action and API endpoint"
decisions:
  - "2026-11-12-bond-app-p7-tablero-de-cinco-columnas-de-ancho-fijo-ready-running-waiting-finished-error-y-registro-con-historia-desde-github-issue"
  - "2026-11-12-bond-app-p7-fin-de-la-entrega-automatica-bond-app-pr-dentro-del-contenedor-pide-entrega-al-orquestador-por-canal-local-sin-token"
  - "2026-11-12-bond-app-p7-borrado-de-tarjeta-con-dialogo-y-borrado-de-rama-remota-en-finished-solo-si-esta-integrada-o-forzado"
---

## Request

**2026-11-12T09:44:02Z**

Manual test by the user (2026-11-12): «el cambio de estado a bloqueado no está funcionando». Root cause, observed live on run run-20261112T093805-4dab81: when pi asks the user a question in text it just ends its turn, and 'herdr agent list' inside the container reports agent_status 'idle' (completion_seq > 0), never 'blocked' ('blocked' only appears for approval/question UIs). Your criterion-3 integration test forced the state with report-agent, so it never exercised a real question.

Fix (decided by the orchestrator, consistent with plan P7: 'Finished = el trabajo terminó (todos los agentes acabaron, o el usuario lo marca)'):
- Waiting = while the run is running, ANY agent of the run is 'blocked', or is 'idle'/'done' after at least one completed turn (completion_seq > 0 in herdr agent list; for single-repo runs use hc's equivalent: status idle/done after its first turn). The card says which agent(s) wait. Back to Running when every agent is 'working' again (or when answered via nudge / typing in its pane).
- Finished = single-repo agent exits 0 (as now), or the user presses a new card action «Terminado» (available in Running and Waiting) which moves the run to finished keeping container and session alive. Add the API endpoint and the button.
- Make sure agents that are idle only because they have not received their first prompt yet do not count as waiting.
- Replace the faked test: a new integration test with a REAL pi on llamaswap whose prompt asks it to ask the user a question before doing anything, WITHOUT report-agent: observe running -> waiting naturally, answer it (nudge), observe -> running, then «Terminado» -> finished. Keep the existing tests green. Unit tests for the new rule.

Do not stop or touch the user's live run run-20261112T093805-4dab81 or its container, nor the orchestrator on port 3000 (it is mine, for the manual test). Same authorization and boundaries as before. Run e2e sequentially. If all verification passes (typecheck, npm test, test:ui, test:integration with both e2e env vars), commit, no push. Short report: rule implemented, the new test and its result, checks, commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p7 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Regla implementada

1. **Detección natural de `waiting` por fin de turno:**
   - En [src/core/orchestrator.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/src/core/orchestrator.ts#L705-L775) (`checkAgentWaiting`), una tarea en ejecución pasa a `waiting` si cualquiera de sus agentes se encuentra en estado `blocked`, o en estado `idle`/`done` habiendo completado al menos un turno:
     - **Hub:** `agent_status` es `'blocked'` o `['idle', 'done']` con `completion_seq > 0` (obtenido con `herdr agent list` dentro del contenedor).
     - **Single-repo:** el terminal tiene `status` `'blocked'` o `['idle', 'done']` con `turn > 0` (obtenido de `hc get <terminal> --json`, parseado en [src/runner/hc-client.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/src/runner/hc-client.ts#L22-L28)).
     - Los agentes recién creados sin turnos completados (`completion_seq === 0` o `turn === 0`) se ignoran y no transicionan la tarea a `waiting`.
   - Vuelve a `running` cuando todos los agentes vuelven a estar activos o tras responderles con `nudgeRun`.
2. **Finalización manual («Terminado»):**
   - Transición `waiting -> finished` habilitada en [src/core/state-machine.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/src/core/state-machine.ts#L27-L35).
   - Método `orchestrator.finishRun(runId)` en [src/core/orchestrator.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/src/core/orchestrator.ts#L660-L685) para marcar `finished` manteniendo contenedor y sesión `hc` vivos.
   - Endpoint HTTP `POST /api/v1/runs/:id/finish` en [src/server/app.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/src/server/app.ts#L280-L298).
   - Acción «Terminado» expuesta en la tarjeta para estados `running` y `waiting` en [app/mods/bond-board/model.js](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/app/mods/bond-board/model.js#L55-L65) y [app/mods/bond-board/main.js](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/app/mods/bond-board/main.js#L265-L295).

---

### Nuevo test de integración y resultado

- Reemplazado el test fáctico con `report-agent` en [tests/integration/hub-sandbox.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/tests/integration/hub-sandbox.test.ts#L105-L165) por un test e2e con un agente **pi real sobre llamaswap (0 USD)** en modo hub:
  1. Se solicita a `pi` hacer una pregunta de confirmación antes de iniciar cualquier cambio.
  2. Al terminar su primer turno (`completion_seq === 1`, `agent_status: 'idle'`), el orquestador detecta el fin de turno y mueve la tarea a `waiting` con `failure_reason: "Esperando respuesta: <agent>"`.
  3. Se envía `nudgeRun` con la respuesta del usuario, reactivando al agente y devolviendo la tarea a `running`.
  4. Se invoca el botón/endpoint «Terminado» (`finishRun`), pasando la tarea a `finished` con contenedor y sesión `hc` preservados.
- **Resultado:** Pasó correctamente (154s) sin errores ni advertencias.

---

### Verificaciones

- `npm run typecheck`: **0 errores**.
- `npm test`: **119/119 unit tests passing** (añadidos tests unitarios para detección por `turn`/`completion_seq` y endpoint `finishRun` en [tests/unit/p7.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/tests/unit/p7.test.ts#L500-L585)).
- `npm run test:ui`: **43/43 UI tests passing** (verificación de `canFinish` y botón «Terminado» en [tests/ui/mods.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p7/tests/ui/mods.test.ts#L115-L125)).
- `npm run test:integration`: **34 passing, 2 skipping** (con `BOND_APP_E2E_SANDBOX` y `BOND_APP_E2E_HUB`).
- Entorno del usuario respetado: el contenedor de prueba del usuario `bond-app-run-20261112T093805-4dab81` y el orquestador en puerto 3000 no se tocaron.

---

### Commit SHA

- `0a7f35d9373d5a0bf4063b99ba2f21950ad5e99c` en `plan/bond-app-p7` (`fix(P7): detect waiting agents on turn completion, add Terminado card action and API endpoint`). Sin push realizado.
