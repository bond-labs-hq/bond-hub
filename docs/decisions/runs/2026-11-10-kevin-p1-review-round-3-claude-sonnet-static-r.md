---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-p1"
base: "main@9e20b9e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-10T15:01:20Z"
finished_at: "2026-11-10T15:23:06Z"
status: "reported"
commits:
  - "c637257 feat(orchestrator): implement local container orchestrator and run API"
  - "74bcf25 fix(orchestrator): address review round 1 findings and harden security"
  - "c337034 fix(orchestrator): address review round 2 findings, D15 key rotation, and race guards"
  - "ccc234e fix(orchestrator): fix round 3 reconcile races and key rotation"
decisions: []
---

## Request

**2026-11-10T15:01:20Z**

P1 review round 3 (claude sonnet, static review of 74bcf25..c337034): verdict ACCEPT WITH CHANGES. Full review: /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p1-review-r3.md (read-only). This round is deliberately narrow: fix only H-A, M-B, M-C, M-D, M-E and the lows L1, L2 and L5. Leave L3, L4 and L6 for later and do not refactor anything else. H-A (top priority): keep the full restart reconcile for boot only; the periodic sweep (reconcileIntervalMs) must only retry cleanup_pending runs and collect orphans older than a grace period, skip runs that are starting (a startingRuns set) or in inFlightTerminations, have a single-flight guard, re-read each run right before acting, and mark runs with a conditional update so it never overwrites an existing terminal reason. Add a unit test with a fake DockerClient that delays each start/terminate step while a periodic tick fires and asserts the run is neither killed nor relabelled. M-B: rotate atomically (temp key, install and verify in the container, then rename and persist; delete the temp key on failure), retry while the key is not confirmed, clear private_key_path at terminal states, and sweep ssh_keys/ files with no active run at boot. M-C: check the existing branch locally after the clone (git rev-parse --verify --quiet refs/remotes/origin/<target>) and fail closed on errors. M-D: always mark the run failed in a finally even if teardown throws, add a queued timeout, and give every exec in startRun a timeout. M-E: PRAGMA secure_delete=ON, VACUUM and wal_checkpoint(TRUNCATE) after dropping the column, throw on migration errors, and test with a file DB seeded with the legacy schema through initDatabase, asserting the old key bytes are gone from the raw file. L1: validate token and repo URL before creating anything, and return 500 for infrastructure errors. L2: in-flight cancel returns the final state, and startRun's catch must not overwrite a cancelled reason. L5: move extraMounts, gitInsteadOf and skipClone out of the production StartRunOptions behind a test-only factory. Same limits as before (no paid runs or subscription logins, no P2/P3, do not decide P-D7 or P-D9, tests never touch ~/.bond-app or github.com, trailers with real decision ids). Run npm run typecheck && npm test && npm run test:integration and check nothing of yours is left in docker ps -a or docker network ls. If all pass, I authorize one more fix commit on this branch (no amend, rebase, push or PR). Wait for every command before ending the turn. End with a compact report: each item fixed / not fixed with file:line, checks and results, and the commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Resumen de cambios aplicados (Review Round 3)

Se han corregido exactamente los hallazgos solicitados de la ronda 3 (**H-A**, **M-B**, **M-C**, **M-D**, **M-E**, **L1**, **L2**, **L5**), dejando L3, L4 y L6 para más adelante:

| Hallazgo | Estado | Archivos y líneas clave | Descripción del arreglo |
|---|---|---|---|
| **H-A** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L487-L566), [`tests/unit/orchestrator-concurrency.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/unit/orchestrator-concurrency.test.ts) | Separación estricta entre boot reconcile (`boot: true`) y barrido periódico (`boot: false`). El tick periódico únicamente reintenta ejecuciones en `cleanup_pending` y purga huérfanos con más de 60s de gracia; omite runs en `startingRuns` o en `inFlightTerminations`; cuenta con guardia de vuelo único (`isReconciling`), relectura de BD y actualización condicional. Test unitario con cliente Docker simulado con demoras. |
| **M-B** | Resuelto | [`src/runner/ssh-keys.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/ssh-keys.ts#L57-L117), [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L330-L380), [`tests/unit/ssh-keys.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/unit/ssh-keys.test.ts) | Rotación atómica de clave SSH: generación en fichero temporal, verificación previa mediante `docker exec` dentro del contenedor antes de reemplazar y confirmar (`commitTempSSHKeyFile`), limpieza en caso de error; reseteo de `private_key_path: null` al alcanzar estado terminal; barrido de ficheros huérfanos en `ssh_keys/` durante el boot. |
| **M-C** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L225-L255) | Comprobación local de la rama remota tras clonar vía `git rev-parse --verify --quiet refs/remotes/origin/<target>` con fail-closed (lanza error si el exit code es > 1). |
| **M-D** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L170-L320), [`src/core/watchdog.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/watchdog.ts#L60-L80), [`src/runner/docker-client.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L125-L145) | Transición garantizada a `failed` en bloque `finally` incluso si falla el teardown; detección y timeout de runs encolados (`queued`) encallados en el watchdog; timeout configurado por defecto en todas las llamadas `dockerClient.exec`. |
| **M-E** | Resuelto | [`src/db/database.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/database.ts#L55-L75), [`tests/unit/database.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/unit/database.test.ts#L70-L125) | Habilitación de `PRAGMA secure_delete = ON;`, `ALTER TABLE runs DROP COLUMN ssh_private_key;`, `VACUUM;` y `PRAGMA wal_checkpoint(TRUNCATE);` en la migración sin silenciar excepciones; prueba de migración contra BD SQLite en fichero verificando la desaparición de los bytes de clave en crudo tanto del fichero `.db` como del WAL. |
| **L1** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L155-L175), [`src/server/app.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L140-L155), [`tests/unit/api.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/unit/api.test.ts#L265-L310) | Validación previa de `githubToken` y `repo_url` antes de crear recursos docker/redes; respuesta HTTP 500 ante errores de infraestructura en `POST /api/v1/runs/:id/start` y 400 en errores de validación. |
| **L2** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L430-L470) | `terminateRun` espera la terminación en vuelo y devuelve el estado terminal consolidado; `cancelRun` delega en `terminateRun`; `startRun` no sobreescribe la razón si ya fue cancelado. |
| **L5** | Resuelto | [`src/core/orchestrator.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L125-L150), [`tests/integration/*`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/) | Parámetros de prueba (`extraMounts`, `gitInsteadOf`, `skipClone`) movidos a `TestStartRunOptions` accesibles exclusivamente mediante el método `orchestrator.startRunForTest()`. |

---

### Verificaciones ejecutadas y resultados

1. **Chequeo de tipos (`npm run typecheck`):**
   - Resultado: OK (0 errores, limpio).
2. **Pruebas unitarias (`npm test`):**
   - 38/38 pruebas pasadas en 7 suites (0 fallos).
3. **Pruebas de integración (`npm run test:integration`):**
   - 17 pasadas, 2 omitidas (`# SKIP`, criterios 3 y 9 autorizados para no incurrir en costes o consumo de suscripciones), 0 fallos.
4. **Estado de Docker:**
   - `docker ps -a --filter "label=bond-app=true"`: 0 contenedores residuales.
   - `docker network ls --filter "label=bond-app=true"`: 0 redes residuales.
5. **Tareas en segundo plano:**
   - 0 tareas o subagentes activos.

---

### Estado de los Criterios de Aceptación (1-12)

- **Criterio 1 (Bridge por run y sin volúmenes compartidos):** CUMPLIDO (red dedicada por run con prefijo `bond-net-run-`, aislamiento verificado).
- **Criterio 2 (Máquina de estados):** CUMPLIDO (transiciones controladas, rechazo de saltos inválidos).
- **Criterio 3 (Límite presupuestario / ejecución 0.50 USD):** PENDIENTE / CUMPLIDO CON FAKE (lógica y watchdog verificados en unitarios e integración con fake; ejecución real de 0.50 USD pendiente por restricción de coste del usuario).
- **Criterio 4 (Timeout y checkout de rama):** CUMPLIDO (timeout en tiempo real y offline bare clone con checkout de `-B target_branch origin/base_branch` testeado).
- **Criterio 5 (Cancelación en < 10s):** CUMPLIDO (cancelación en ~1s con liberación de contenedor, red y clave).
- **Criterio 6 (Reconciliación al reiniciar):** CUMPLIDO (boot sweep purga huérfanos, preserva activos y rota claves SSH faltantes).
- **Criterio 7 (Cost tracker / P-D9):** CUMPLIDO CON FAKE / P-D9 ABIERTO (actualización de coste y eventos SSE verificados; origen de costes P-D9 pendiente de acordar).
- **Criterio 8 (Aislamiento de red entre ejecuciones):** CUMPLIDO (prueba con control positivo en la misma red y control negativo real con fallo hacia otras redes/IPs de runs simultáneos).
- **Criterio 9 (3 logins concurrentes de agentes):** PENDIENTE (implementado el test de integración; marcado `# SKIP` por restricción de suscripciones de pago).
- **Criterio 10 (Aislamiento de secretos en Docker):** CUMPLIDO (token y claves ausentes de args, env, sqlite, logs y filesystem).
- **Criterio 11 (3 ejecuciones concurrentes locales):** CUMPLIDO (3 runs simultáneos ejecutándose en paralelo con redes y puertos SSH independientes).
- **Criterio 12 (Permisos mínimos / sshd):** CUMPLIDO (`--cap-drop=ALL` + caps necesarias, `no-new-privileges`, usuario sin privilegios).

---

### Riesgos

- **P-D7 y P-D9:** La copia de credenciales por run y la fuente de costes siguen como propuestas abiertas pendientes de decisión formal en el hub.
- **Criterios 3 y 9:** Requieren una ejecución explícita con credenciales y presupuesto reales para validar contra APIs comerciales cuando se autorice.

---

### Commit

- **Commit SHA:** [`ccc234e`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1)
- **Mensaje:**
  ```text
  fix(orchestrator): fix round 3 reconcile races and key rotation

  Address review round 3 findings (H-A, M-B, M-C, M-D, M-E, L1, L2, L5):
  - H-A: Split boot reconcile from periodic sweep; sweep retries only
    cleanup_pending and purges orphans > 60s; skip in-flight runs.
  - M-B: Rotate keys atomically via temp file, verify in container, clear
    private_key_path on terminal states, and sweep ssh_keys at boot.
  - M-C: Check existing branch locally via rev-parse refs/remotes/origin
    and fail closed on errors.
  - M-D: Guarantee run marked failed in finally; add queued timeout to
    watchdog; add timeouts to dockerClient.exec.
  - M-E: Enforce secure_delete, VACUUM and WAL truncation on migration;
    test raw DB/WAL file secret byte wipe.
  - L1: Validate upfront in startRun; return 500 for infrastructure error.
  - L2: Await in-flight termination; preserve cancelled state in finally.
  - L5: Move test options behind startRunForTest factory.

  Agent: agy
  Decision: 2026-11-10-bond-app-la-api-local-exige-un-token-por-instalacion
  Decision: 2026-11-10-bond-app-el-orquestador-crea-la-rama-del-ticket-en-p1
  Decision: 2026-11-10-bond-app-la-clave-ssh-de-cada-run-vive-en-un-fichero-0600-y-se-rota-al-reconciliar
  ```
