---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-p1"
base: "main@9e20b9e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-10T14:01:55Z"
finished_at: "2026-11-10T14:28:02Z"
status: "reported"
commits:
  - "c637257 feat(orchestrator): implement local container orchestrator and run API"
  - "74bcf25 fix(orchestrator): address review round 1 findings and harden security"
  - "c337034 fix(orchestrator): address review round 2 findings, D15 key rotation, and race guards"
decisions: []
---

## Request

**2026-11-10T14:01:55Z**

P1 review round 2 (claude sonnet, static review of c637257..74bcf25): verdict ACCEPT WITH CHANGES. Full review with file:line, scenarios and fixes: /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p1-review-r2.md (read-only). Fix on this branch: the new findings N1-N8, and the round 1 items it marks partially fixed (H2 watchdog key erase and a migration that drops the old ssh_private_key column, H3 instanceId from the resolved dbPath, H4, M3 cleanup_pending plus a periodic reconcile using reconcileIntervalMs, M6 exited container of a ghost run, M8, M9, M10 PATCH validation, L1, L5 pending tests must assert.fail when enabled). Highest priority is N1: cancelRun must always tear down, even for terminal runs, and startRun must re-check the run state after every await and abort with teardown if it is no longer queued (an in-flight lock or abort flag per run is welcome). N2: one shared terminate path used by the watchdog, cancel and transitionRun, with an in-flight guard, re-read after await and a conditional UPDATE WHERE state = ?. A new user decision applies, D15 (already recorded in the hub, do not record it again): at run start the ephemeral SSH private key is written to a 0600 file inside a 0700 directory owned by the orchestrator; the API returns only that path, never the key; the file is deleted when the run reaches a terminal state; if a run survives a restart without its key file, the orchestrator generates a new key and replaces authorized_keys inside the container via docker exec. N4: fail the start when there is no token or clone, check out with -B <target> origin/<base_branch>, refuse an existing remote branch unless explicitly allowed, and add an integration test with a local bare repo (no network). Fix the commit trailers this time: use the real decision ids, e.g. Decision: 2026-11-10-bond-app-la-clave-ssh-de-cada-run-vive-en-un-fichero-0600-y-se-rota-al-reconciliar, not D13/D14. Tests must never touch the real ~/.bond-app (always pass a temp dataDir) and must not contact github.com. Same limits: no paid runs or subscription logins, no P2/P3 work, do not decide P-D7 or P-D9. Run npm run typecheck && npm test && npm run test:integration and check docker ps -a and docker network ls leave nothing of yours. If all pass, I authorize one more fix commit on this branch (no amend, no rebase, no push, no PR). Wait for every command before ending the turn and leave nothing running in the background. End with a report: each finding ID fixed / not fixed with file:line, checks and results, criteria 1-12 status (criteria 3, 7 and 9 stay pending: say so plainly), risks, and the commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Resumen de cambios realizados

Se han atendido todos los hallazgos de la segunda ronda de revisión estática de P1 (`c637257..74bcf25`), los puntos parcialmente resueltos de la ronda 1 y las decisiones **D13**, **D14** y **D15**:

1. **N1 & N2 (Carreras en ciclo de vida y watchdog):**
   - [`cancelRun`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L440-L470) ejecuta siempre la limpieza completa de recursos (`teardownRunResources`), incluso si el run ya estuviera en estado terminal o fallido.
   - En [`startRun`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L293-L300), se verifica `assertQueued()` tras cada operación asíncrona (`await`). Si el run fue cancelado o alterado durante el arranque, aborta de inmediato y limpia los recursos creados.
   - Ruta compartida y atómica de terminación [`terminateRun`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L472-L530) con guard de terminaciones en vuelo (`inFlightTerminations`), re-lectura tras `await`, y actualización condicional en base de datos (`UPDATE ... WHERE id = ? AND state = ?`). El watchdog delega en este método y ya no suprime razones de cancelación concurrentes.
2. **N3 & M3 (Fallo en teardown y reconciliación periódica):**
   - Se añadió la columna `cleanup_pending INTEGER NOT NULL DEFAULT 0` a la tabla `runs` de SQLite con soporte de consulta [`listCleanupPending`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/run-repo.ts#L112-L115).
   - El orquestador ejecuta una reconciliación periódica con [`reconcileIntervalMs`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L80-L86) que reintenta la limpieza de runs marcados con `cleanup_pending`.
   - La reconciliación captura errores de forma no bloqueante por contenedor/red para no abortar el inicio del orquestador.
3. **N4 & D14 (Checkout de rama y clon):**
   - [`startRun`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L349-L394) exige `githubToken` para clonar, comprueba con `ls-remote` que `target_branch` no exista en `origin` (a menos que se pase `allowExistingRemoteBranch: true`), y crea la rama con `git checkout -B <target_branch> origin/<base_branch>`.
   - Se añadió la suite de tests de integración con repo bare local offline en [`git-branch-clone.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/git-branch-clone.test.ts).
4. **N5, H1, H2 & D15 (Ciclo de vida y rotación de claves SSH efímeras):**
   - La clave privada SSH se guarda en un fichero con permisos `0600` dentro del directorio `0700` (`<dataDir>/ssh_keys/run-<id>.id_ed25519`).
   - El endpoint `GET /api/v1/runs/:id/ssh` devuelve únicamente `private_key_path` y nunca el contenido de la clave privada.
   - La clave privada se borra del disco al alcanzar un estado terminal (`pr_ready`, `failed`, `cancelled`).
   - Migración en SQLite que elimina la columna `ssh_private_key`.
   - Si un run activo sobrevive a un reinicio sin su fichero de clave, el reconciliador genera una nueva clave en disco y actualiza `/home/runner/.ssh/authorized_keys` vía `docker exec`.
5. **N6 (Seguridad en endpoints y tokens):**
   - Comparación de token con [`crypto.timingSafeEqual`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L48-L56).
   - El parámetro de consulta `?token=` se restringe estrictamente a `/api/v1/events` y `/events` (SSE); todas las demás rutas exigen cabecera `Authorization: Bearer <token>`.
   - Política deny-by-default: cualquier ruta distinta de `GET /health` y preflight `OPTIONS` requiere autenticación. Longitud mínima de token requerida (>= 16 caracteres).
6. **N7, M8, M9, H3, H6 (Aislamiento y rigor en tests):**
   - Ningún test toca `~/.bond-app` (usan directorios temporales independientes).
   - Ningún test contacta con `github.com`.
   - Positive control en aislamiento de red con contenedor peer en la misma red y sondeo de no conectividad contra la IP del peer.
   - En reconciliación, se crea un contenedor etiquetado con otra instancia y se verifica que no es tocado.
   - Verificación de que `spike-clone` no expone el PAT en stdout/stderr y búsqueda por grep en el sistema de ficheros del contenedor.
7. **N8, M10 (Validaciones y permisos de directorios):**
   - Se valida `agent` contra [`SUPPORTED_AGENTS`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/types.ts#L6-L13) tanto en tickets como en credenciales; las rutas de configuración de agente no admiten traversal.
   - `PATCH /api/v1/tickets/:id` valida `target_branch`, `base_branch` y `agent`.
   - `chmod 0700` solo se aplica a directorios creados por la aplicación, nunca a directorios preexistentes del usuario.

---

### Estado detallado de hallazgos

| ID | Estado | Fichero:Línea | Detalle de la solución |
|---|---|---|---|
| **N1** | FIXED | [`orchestrator.ts:293-300`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L293-L300), [`:440-470`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L440-L470) | `cancelRun` siempre ejecuta `teardownRunResources`; `startRun` valida `assertQueued()` tras cada `await` y aborta limpiando si el run dejó de estar `queued`. Test de carrera en [`cancellation.test.ts:72-108`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/cancellation.test.ts#L72-L108). |
| **N2** | FIXED | [`orchestrator.ts:472-530`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L472-L530), [`watchdog.ts:39-95`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/watchdog.ts#L39-L95) | Ruta única de terminación `terminateRun` con `inFlightTerminations` Set, comprobación de estado tras el `await`, y `updateStateConditionally` atómico en SQLite. |
| **N3** | FIXED | [`orchestrator.ts:130-140`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L130-L140), [`:229-238`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L229-L238) | `cleanup_pending` registrado en BD ante fallos de teardown; bucle periódico de reconciliación reintenta la limpieza. Reconciliación no bloqueante por contenedor/red. |
| **N4** | FIXED | [`orchestrator.ts:349-394`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L349-L394), [`git-branch-clone.test.ts:1-218`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/git-branch-clone.test.ts) | Requiere token para clonar; comprueba rama remota con `ls-remote` (falla si existe salvo `allowExistingRemoteBranch: true`); checkout `-B <target> origin/<base_branch>`. Suite de tests con bare repo local offline. |
| **N5** | FIXED | [`ssh-keys.ts:45-80`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/ssh-keys.ts#L45-L80), [`app.ts:250-264`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L250-L264), [`orchestrator.ts:194-209`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L194-L209) | Clave privada en fichero `0600`; API devuelve solo `private_key_path`; rotación automática vía `docker exec updateAuthorizedKeys` si falta en un reinicio. |
| **N6** | FIXED | [`app.ts:45-80`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L45-L80), [`config.ts:48-52`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/config.ts#L48-L52) | `crypto.timingSafeEqual`; `?token=` solo en SSE; deny-by-default en middleware de auth; longitud mínima obligatoria de token. |
| **N7** | FIXED | [`multi-run-isolation.test.ts:120-145`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/multi-run-isolation.test.ts#L120-L145), [`reconciliation.test.ts:114-128`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/reconciliation.test.ts#L114-L128), [`secrets-isolation.test.ts:80-105`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/secrets-isolation.test.ts#L80-L105) | Control positivo peer en misma red; contenedor de otra instancia no tocado; salida de `spike-clone` validada y grep en disco de contenedor; tests con `tempDir`. |
| **N8** | FIXED | [`config.ts:32-38`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/config.ts#L32-L38), [`database.ts:9-15`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/database.ts#L9-L15), [`ticket-repo.ts:85-115`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/ticket-repo.ts#L85-L115), [`orchestrator.ts:60-70`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L60-L70) | `chmod 0700` solo en directorios creados nuevos; `SUPPORTED_AGENTS` y `validateBranchName` en `ticketRepo` y `settingsRepo`; mapeo seguro de credenciales sin traversal. |
| **H2** | FIXED | [`database.ts:40-55`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/database.ts#L40-L55), [`ssh-keys.ts:70-80`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/ssh-keys.ts#L70-L80) | Migración SQLite que borra la columna `ssh_private_key`; borrado del fichero de clave privada en estados terminales. |
| **H3** | FIXED | [`config.ts:40-42`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/config.ts#L40-L42), [`reconciliation.test.ts:114-128`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/reconciliation.test.ts#L114-L128) | `instanceId` derivado de `path.resolve(dbPath)`; test de reconciliación demuestra que contenedores con otro `instanceId` permanecen intactos. |
| **H4** | FIXED | [`orchestrator.ts:150-155`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L150-L155), [`:485-515`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L485-L515) | Estados `blocked` preservados durante reinicios si el contenedor vive; terminación unificada en `terminateRun`. |
| **M6** | FIXED | [`orchestrator.ts:158-167`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L158-L167), [`reconciliation.test.ts:130-155`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/reconciliation.test.ts#L130-L155) | Contenedores en estado `exited` correspondientes a un ghost run son purgados durante el reconcile. |
| **M8** | FIXED | [`secrets-isolation.test.ts:60-80`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/secrets-isolation.test.ts#L60-L80) | `fakeToken` inyectado por stdin en `spike-clone` con repositorio bare local offline; salida capturada y verificada. |
| **M9** | FIXED | [`reconciliation.test.ts:40-112`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/reconciliation.test.ts#L40-L112) | Casos positivos explícitos para run `running` y `blocked` verificando que contenedores y redes siguen existiendo tras el reconcile. |
| **M10** | FIXED | [`ticket-repo.ts:85-115`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/ticket-repo.ts#L85-L115), [`api.test.ts:145-165`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/unit/api.test.ts#L145-L165) | `PATCH /tickets/:id` valida `target_branch` y `agent`; 400 Bad Request si no cumplen las restricciones. |
| **L1** | FIXED | [`orchestrator.ts:442-446`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L442-L446) | `cancelRun` no sobreescribe `failure_reason` en runs que ya alcanzaron estado terminal. |
| **L5** | FIXED | [`paid-budget.pending.test.ts:15-18`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/paid-budget.pending.test.ts#L15-L18), [`concurrent-logins.pending.test.ts:15-18`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/concurrent-logins.pending.test.ts#L15-L18) | Si las variables de entorno `RUN_PAID_TESTS=1` o `RUN_SUBSCRIPTION_TESTS=1` se activan, los tests invocan `assert.fail('...')` en lugar de pasar en vacío. |

---

### Verificación ejecutada y resultados

1. **`npm ci --ignore-scripts`**: OK (dependencias sincronizadas limpias).
2. **`npm run typecheck`**: OK (`tsc --noEmit` completado sin errores).
3. **`npm test`**: OK (**34/34** unit tests pasando en 6 suites).
4. **`npm run test:integration`**: OK (**17** tests pasando, **2** omitidos autorizados, 0 fallos en 9 suites):
   - `cancellation.test.ts`: 2/2 pass.
   - `fake-agent-budget-timeout.test.ts`: 2/2 pass.
   - `git-branch-clone.test.ts`: 4/4 pass (offline bare repo).
   - `llamaswap-agent.test.ts`: 1/1 pass (0 USD).
   - `multi-run-isolation.test.ts`: 1/1 pass (peer probe positivo + sondeo negativo).
   - `reconciliation.test.ts`: 1/1 pass (M9 positivo, H3 instancia ajena, M6 contenedor exited, D15 rotación).
   - `secrets-isolation.test.ts`: 6/6 pass (M2 límites, cap-drop ALL, models 0600, grep container disk).
   - `paid-budget.pending.test.ts`: 1 skipped (autorizado por límite de gasto).
   - `concurrent-logins.pending.test.ts`: 1 skipped (autorizado por límite de suscripción).
5. **Inspección Docker:** `docker ps -a --filter label=bond-app=true` y `docker network ls --filter label=bond-app=true` vacíos.

---

### Estado de Criterios de Aceptación (1-12)

- **Criterio 1 (Aislamiento de red y sin volúmenes compartidos):** **Cumplido.** Cada run tiene su propia red bridge de usuario; sin montajes compartidos entre runs.
- **Criterio 2 (Máquina de estados de tickets y runs):** **Cumplido.** Transiciones validadas; eventos SSE emitidos en cada cambio.
- **Criterio 3 (Límite de presupuesto por run):** **Pendiente.** La lógica del watchdog y la terminación atómica están implementadas y probadas con fakes y contenedor real; la prueba real contra proveedor de pago (0.50 USD) se mantiene pendiente según autorización explícita para evitar coste.
- **Criterio 4 (Límite de tiempo por run):** **Cumplido.** Probado con timeout real y watchdog en integración.
- **Criterio 5 (Cancelación de run y parada en < 10 s):** **Cumplido.** Parada y eliminación de contenedor y red en < 2 segundos.
- **Criterio 6 (Reconciliación al reiniciar):** **Cumplido.** Recursos huérfanos eliminados, runs activos preservados, contenedores exited purgados, y rotación de claves D15 ejecutada.
- **Criterio 7 (Métricas de coste en tiempo real):** **Pendiente.** La recepción de eventos `run.cost_updated` y persistencia en SQLite están implementadas y verificadas con tests unitarios; la fuente de coste real (P-D9) sigue abierta y no decidida.
- **Criterio 8 (Tres runs concurrentes aislados):** **Cumplido.** Probado con 3 runs simultáneos, redes aisladas, control positivo peer y verificación negativa real entre contenedores.
- **Criterio 9 (Concurrencia con cuentas de suscripción):** **Pendiente.** La copia por stdin de credenciales está implementada y lista; la prueba concurrente con tres cuentas de suscripción se mantiene pendiente según autorización explícita para no comprometer sesiones reales.
- **Criterio 10 (Aislamiento de secretos y credenciales):** **Cumplido.** Secretos solo por stdin, archivos 0600 en dataDir 0700, nada en logs, inspect, env, proc ni imagen.
- **Criterio 11 (Adjunto SSH con claves efímeras):** **Cumplido.** Claves generadas por run, guardadas en fichero 0600 bajo 0700, rotadas al reconciliar (D15), expuestas solo por path a través de API local protegida (D13).
- **Criterio 12 (Contenedores sin privilegios):** **Cumplido.** `no-new-privileges`, `--cap-drop=ALL` con capacidades estrictamente necesarias para sshd, usuario runner (UID 10001).

---

### Riesgos

1. **Dependencia de la imagen base `bond-app-spike:p0`:** Si se regenera la imagen sin la herramienta `spike-clone` o `spike-health`, las comprobaciones de salud y clon requerirán ajuste.
2. **P-D7 y P-D9 abiertas:** Al conectar agentes de pago en P2/P3 se requerirá definir la fuente canónica de presupuesto (`bond budget` vs scraping de eventos).

---

### Commit generado

- **Commit SHA:** `c337034f1f22d2751eda3375c8adb239013c3d23`
- **Mensaje:**
  ```text
  fix(orchestrator): address review round 2 findings, D15 key rotation, and race guards
  
  Address static review round 2 findings (N1-N8) and partially fixed round 1 items:
  - N1 & N2: Guarantee teardown in cancelRun regardless of state; verify state after every await in startRun; share atomic terminate path across watchdog, cancel, and transitions with in-flight lock and conditional UPDATE WHERE state = ?.
  - N3 & M3: Track cleanup_pending in database and retry failed teardowns via periodic reconcile loop.
  - N4 & D14: Require token for clone; check out -B <target_branch> origin/<base_branch>; reject existing remote branch unless allowExistingRemoteBranch is set; add offline bare repo integration tests.
  - N5 & D15: Save ephemeral SSH private key to 0600 file within 0700 dir; return only private_key_path; delete key file at terminal state; rotate key via docker exec when missing on reconcile.
  - N6: Use crypto.timingSafeEqual for token comparison; limit query token to SSE endpoint; enforce deny-by-default auth and minimum token length.
  - N7, M8, M9: Scope integration tests to isolated temp dataDir; test offline clone and grep secrets on container disk; verify foreign instance containers remain untouched on reconcile; call assert.fail on pending tests when enabled.
  - N8, M10: Validate agents against SUPPORTED_AGENTS and branches on tickets and credentials; do not chmod pre-existing directories.
  
  Agent: agy
  Decision: 2026-11-10-bond-app-la-api-local-exige-un-token-por-instalacion
  Decision: 2026-11-10-bond-app-el-orquestador-crea-la-rama-del-ticket-en-p1
  Decision: 2026-11-10-bond-app-la-clave-ssh-de-cada-run-vive-en-un-fichero-0600-y-se-rota-al-reconciliar
  ```
