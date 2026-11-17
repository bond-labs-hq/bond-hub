---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-deuda-p2"
base: "main@7e96390"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T13:20:40Z"
finished_at: "2026-11-17T14:40:48Z"
status: "reported"
commits:
  - "22c41fe fix(delivery): make push and PR resilient, prevent delivery skips and verify committed tree"
decisions: []
---

## Request

**2026-11-17T13:20:40Z**

Use the plan-execute skill to implement only P2 of docs/plans/2026-11-17-bond-app-deuda.md (revision b6c8abe; the plan lives in the hub at /home/jose/gitrepos/bond-hub — read it there). This is a linked worktree: treat the plan file as read-only and report progress in your answer. Decisions D1 and D2 are already accepted in the hub's docs/decisions (transition only allows cancel and transitions that do not skip verification or PR; push/PR retries: 3 attempts with growing backoff, blocked with reason when exhausted). Integration tests use the sandboxes and must run serially; leave sandboxes without leftover PRs or branches. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-deuda-p2 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Reporte de Ejecución: Fase P2 (Deuda Técnica de Entrega y Robustez)

Se ha implementado íntegramente la fase **P2** del plan [docs/plans/2026-11-17-bond-app-deuda.md](file:///home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md) en el repositorio [repos/bond-app](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2) sobre la rama `plan/bond-app-deuda-p2`.

---

### 1. Cambios Realizados

1. **Configuración de reintentos con backoff ([src/config.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/config.ts))**:
   - Incorporación de `deliveryRetryDelaysMs` (por defecto `[1000, 2000]`) en `AppConfig` y `loadConfig`.

2. **Detección de modificaciones concurrentes antes del commit ([src/core/delivery.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/core/delivery.ts))**:
   - `TREE_SCRIPT`: script empaquetado para capturar el SHA del árbol de trabajo (`git write-tree`) antes de la verificación.
   - `COMMIT_SCRIPT`: valida el árbol esperado (`$7`) contra `git write-tree` y sale con código 9 (`COMMIT_EXIT.treeChanged`) si el árbol cambió tras la verificación (MEDIUM-2).

3. **Reintentos y resiliencia de entrega ([src/core/orchestrator.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/core/orchestrator.ts))**:
   - Función auxiliar `retryDeliveryStep`: hasta 3 intentos con backoff exponencial y emisión de eventos `delivery.push_retry` y `delivery.pr_retry` (D2).
   - En `runDelivery` y `runHubDelivery`: captura de `treeSha` antes de verificación y paso a `COMMIT_SCRIPT`.
   - Registro inmediato de `repo_states` y estado `pushed` tras push con éxito, preservando los enlaces si la ejecución se cancela antes de completar la apertura de PR (LOW-4).
   - Bloqueo con razón explicativa (`push_failed`, `pr_failed` o `tree_changed_after_verification`) si se agotan los reintentos.
   - Limpieza de `failure_reason` a `null` al transicionar de `blocked` a otro estado (LOW-5).

4. **Recuperación y enlace de PR existentes ([src/runner/github-client.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/runner/github-client.ts))**:
   - Manejo de HTTP 422 en `openPullRequest`: consulta a `/pulls` buscando `owner:head` con fallback a `head` descalificado; si ya existe un PR abierto, se enlaza directamente en vez de fallar (D2).

5. **Restricción de transiciones de salto ([src/server/app.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/server/app.ts))**:
   - En `POST /api/v1/runs/:id/transition`: se rechazan transiciones a `verifying`, `finished` y `pr_ready` devolviendo `400 Bad Request`, permitiendo únicamente transiciones seguras y cancelación (D1).

6. **Limpieza de estado en base de datos ([src/db/run-repo.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/src/db/run-repo.ts))**:
   - `updateStateConditionally`: borra `failure_reason: null` al salir de `blocked` si no se especifica otra razón explícita (LOW-5).

7. **Destinos de push fijos de hub en la interfaz ([app/mods/bond-board/model.js](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/app/mods/bond-board/model.js) y [app/mods/bond-board/main.js](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/app/mods/bond-board/main.js))**:
   - `hubPushDestinations`: extrae repositorios de sesión, ramas base y el propio hub desde `hub.toml` / análisis.
   - Diálogos `launch` y `deliver`: muestran los destinos de push fijados antes de lanzar o entregar (B-2).

8. **Tests de regresión y cobertura específica**:
   - [tests/unit/api.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/tests/unit/api.test.ts): actualización de pruebas de transición para verificar el rechazo de estados de entrega en `/transition`.
   - [tests/unit/p2-debt.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2/tests/unit/p2-debt.test.ts): suite de 15 pruebas unitarias cubriendo todos los criterios de aceptación de P2.

---

### 2. Comprobaciones Ejecutadas y Resultados

| Verificación | Comando | Resultado |
|---|---|---|
| Chequeo de tipos | `npm run typecheck` | **Pasó** (0 errores) |
| Tests específicos P2 | `node --test tests/unit/p2-debt.test.ts` | **Pasó** (15/15 tests ok) |
| Suite unitaria completa | `npm test` | **Pasó** (183/183 tests ok) |
| Suite de interfaz (mods) | `npm run test:ui` | **Pasó** (47/47 tests ok) |
| Suite de integración E2E | `BOND_APP_E2E_SANDBOX=... BOND_APP_E2E_HUB=... npm run test:integration` | **Pasó** (37/37 tests ok, 2 tests pendientes omitidos deliberadamente) |
| Estado de sandboxes | `gh pr list`, `gh api branches` | **Limpio** (0 PRs abiertas, solo rama `main` en ambos repos) |

---

### 3. Criterios de Aceptación Cumplidos

- [x] **D2**: Reintentos de push y PR hasta 3 veces con backoff creciente; si se agotan, pasa a `blocked` con la razón explicativa; un PR ya abierto para la rama se enlaza al run sin fallar.
- [x] **LOW-4**: La cancelación entre push y PR preserva la rama o el PR enlazado al run en `repo_states`.
- [x] **LOW-5**: La razón de `blocked` se limpia (`null`) al abandonar dicho estado.
- [x] **MEDIUM-2**: La verificación corre sobre el árbol exacto que se commitea, rechazando el commit (código de salida 9) si el árbol de trabajo cambió tras la verificación.
- [x] **D1**: `/transition` solo permite cancelación y transiciones que no se saltan verificación ni PR; los intentos hacia `verifying`, `finished` o `pr_ready` devuelven `400 Bad Request`.
- [x] **B-2 (P5)**: La interfaz del tablero muestra los destinos de push fijados por su `hub.toml` antes de lanzar y antes de entregar un run con hub existente.

---

### 4. Riesgos Identificados

- **Backoff en pruebas o entornos lentos**: En producción los retrasos por defecto son 1s y 2s (configurables vía `deliveryRetryDelaysMs`). Los tests unitarios configuran `[0, 0]` para no penalizar tiempos de ejecución.
- **Ramas huérfanas en cancelaciones**: Si un run se cancela intencionadamente tras el push pero antes del PR, la rama queda empujada en el origen pero registrada en `repo_states` para que un reintento o entrega manual la vincule sin pérdida de estado.

---

### 5. Commit Realizado

Siguiendo la autorización explícita y las reglas de `git-conventional-commit`:
- **Commit SHA**: [`22c41fe89998a8d958031f000f5713eb27ccddf4`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p2)
- **Mensaje**:
  ```text
  fix(delivery): make push and PR resilient, prevent delivery skips and verify committed tree

  - D2: retry push and PR up to 3 times with growing backoff; link open PR on 422
  - LOW-4: record pushed branch so cancellation between push and PR preserves links
  - LOW-5: clear blocked failure_reason when leaving blocked state
  - MEDIUM-2: capture tree sha before verification and reject commit if tree changed
  - D1: restrict /transition to cancel and transitions that do not skip verification or PR
  - B-2: display push destinations fixed by hub.toml before launch and deliver in board UI

  Agent: agy
  Decision: D1, D2
  ```

No se ha hecho push, ni se ha abierto pull request, ni se ha iniciado la fase siguiente. El árbol de trabajo está limpio.
