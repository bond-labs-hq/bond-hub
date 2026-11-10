---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-p1"
base: "main@9e20b9e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-10T13:27:45Z"
finished_at: "2026-11-10T13:50:10Z"
status: "reported"
commits:
  - "c637257 feat(orchestrator): implement local container orchestrator and run API"
  - "74bcf25 fix(orchestrator): address review round 1 findings and harden security"
decisions: []
---

## Request

**2026-11-10T13:27:45Z**

P1 review round 1 (claude sonnet, static review of c637257): verdict REJECT until the high findings are fixed. The full review, with file:line, failure scenarios and suggested fixes, is at /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p1-review.md (read-only). I verified H1, H2, H3, H5 and H6 against the code. Fix on this branch: all HIGH findings H1-H6, all MEDIUM findings M1-M10, and LOW L1, L4, L5, L6. Two user decisions apply (already recorded in the hub, do not record them again): D13, the local API requires a per-install token, generated into a 0600 file in the orchestrator data directory and required as 'Authorization: Bearer <token>' on every API and SSE route; no wildcard CORS (allow only a configurable board origin), reject non-loopback Host headers, refuse to start on a non-loopback interface; credentials endpoints return summaries only and never the SSH private key. D14, the orchestrator creates and checks out the ticket branch (target_branch, default feat/<ticket>) in the container clone when the run starts, before launching the agent; P3 will only commit, push and open the PR. Rules for this round: every negative test needs a positive control so it can actually fail (criterion 8: wait for health, show the probe reaches a peer on the same network or its own IP:2222, distinguish a timeout or unreachable block from a refusal; deletion checks must fail on daemon errors, not only 'not found'); integration tests must scope everything they create and purge to a test instance label so they can never touch real runs; keep secrets out of argv, env, logs, SQLite and the image. Same limits as before: no paid runs or subscription logins, no P2/P3 work, do not decide P-D7 or P-D9. Then run npm run typecheck && npm test && npm run test:integration, and check docker ps -a and docker network ls show nothing of yours left. If everything passes, I authorize one more commit on this branch with the git-conventional-commit skill (fix commit on top of c637257, do not amend or rebase); no push, no PR. Wait for every command to finish before ending your turn and do not leave anything running in the background. End with a report: each finding ID with fixed / not fixed (and why) and the file:line of the fix, checks and results, criteria 1-12 status, risks, and the commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe de Corrección P1 (Revisión Ronda 1)

Se han corregido todos los hallazgos solicitados en la rama `plan/bond-app-p1`: **H1–H6**, **M1–M10**, y **L1, L4, L5, L6**, aplicando las decisiones de usuario **D13** y **D14**. Se ha generado un commit de corrección convencional sobre `c637257`.

---

## 1. Estado de los Hallazgos

| ID | Estado | Descripción y Fichero:Línea de la Solución |
| :--- | :--- | :--- |
| **H1** | **Corregido** | [src/server/app.ts:13-52](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L13-L52), [src/config.ts:26-64](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/config.ts#L26-L64). **D13**: Se rechazan cabeceras `Host` no loopback (403), se elimina el wildcard CORS permitiendo únicamente `boardOrigin`, se requiere token Bearer generado en fichero `0600` (`<dataDir>/token`) para todas las rutas API y SSE (401 si falta o no coincide), se rechaza inicio en interfaces no loopback, `/ssh` devuelve solo parámetros de conexión y las credenciales devuelven solo resúmenes sin claves privadas ni secretos. |
| **H2** | **Corregido** | [src/core/orchestrator.ts:29-30](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L29-L30), [src/db/database.ts:54-67](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/database.ts#L54-L67), [src/db/run-repo.ts:17-25](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/run-repo.ts#L17-L25). La clave privada SSH efímera se mantiene exclusivamente en memoria (`activePrivateKeys: Map<string, string>`) y se purga al alcanzar un estado terminal. Se eliminó la columna `ssh_private_key` de la tabla `runs` de SQLite y del repositorio. |
| **H3** | **Corregido** | [src/runner/docker-client.ts:55-57](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L55-L57), [src/core/orchestrator.ts:86-140](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L86-L140). Todos los contenedores y redes llevan la etiqueta `bond-app-instance=<instanceId>`. `reconcile()`, `listManagedContainers()` y `listManagedNetworks()` filtran por `instanceId`, aislando instancias de prueba y entornos paralelos sin interferir con runs reales. |
| **H4** | **Corregido** | [src/core/orchestrator.ts:262-285](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L262-L285), [src/core/watchdog.ts:47-49](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/watchdog.ts#L47-L49), [src/db/run-repo.ts:55-62](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/run-repo.ts#L55-L62). `transitionRun` invoca automáticamente el hook de teardown (`teardownRunResources`) ante estados terminales (`failed`, `pr_ready`). `listActive` y el watchdog incluyen el estado `blocked`. |
| **H5** | **Corregido** | [src/runner/docker-client.ts:237-253](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L237-L253). `injectStdin` ahora registra un listener `child.stdin.on('error', ...)` para capturar errores `EPIPE` sin tumbar el proceso Node, junto con un temporizador de timeout de 30 segundos que mata al hijo y rechaza la promesa limpiamente. |
| **H6** | **Corregido** | [tests/integration/multi-run-isolation.test.ts:59-162](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/multi-run-isolation.test.ts#L59-L162). La prueba espera salud en los 3 contenedores (`waitForHealthy`). Incorpora un control positivo (conexión a la IP propia en `:2222` verificando que sshd está escuchando) y un test negativo que distingue `TIMEOUT` / `EHOSTUNREACH` / `ENETUNREACH` (aislamiento de red, exit 2) de `ECONNREFUSED` (exit 3) o éxito (exit 0). También comprueba inaccesibilidad del puerto publicado del peer vía gateway. |
| **M1** | **Corregido** | [src/types.ts:52-55](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/types.ts#L52-L55), [src/db/ticket-repo.ts:17-19](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/ticket-repo.ts#L17-L19), [src/core/orchestrator.ts:206-215](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L206-L215), [spike/spike-clone.sh:8](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/spike/spike-clone.sh#L8). `validateGitHubUrl` valida estrictamente `^https://github\.com/[\w.-]+/[\w.-]+(\.git)?$`, se pasa `--` antes de la URL y `spike-clone.sh` acepta `--`. |
| **M2** | **Corregido** | [src/config.ts:21-23](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/config.ts#L21-L23), [src/runner/docker-client.ts:164-169](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L164-L169), [tests/integration/secrets-isolation.test.ts:79-92](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/secrets-isolation.test.ts#L79-L92). Se configuran y aplican límites de recursos `--cpus=2`, `--memory=2g`, `--pids-limit=200` y se validan con aserciones en `inspect`. |
| **M3** | **Corregido** | [src/runner/docker-client.ts:77-86](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L77-L86), [src/core/watchdog.ts:104-120](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/watchdog.ts#L104-L120). `removeNetwork` y `stopAndRemoveContainer` relanzan errores del daemon (excepto "not found"). El watchdog y la cancelación ejecutan la eliminación del contenedor antes de cambiar el estado en base de datos. |
| **M4** | **Corregido** | [src/core/orchestrator.ts:248-250](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L248-L250), [src/core/watchdog.ts:103](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/watchdog.ts#L103). Se deriva siempre el nombre `bond-app-${run.id}` en caso de que `container_name` sea nulo, garantizando el borrado de contenedores en estado `Created`. |
| **M5** | **Corregido** | [src/runner/docker-client.ts:144-193](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L144-L193). Se eliminó `findFreePort` para evitar carreras; se publica dinámicamente con `-p 127.0.0.1:0:2222` y se descubre el puerto asignado atómicamente con `docker port <container> 2222`. |
| **M6** | **Corregido** | [src/runner/docker-client.ts:101-102](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L101-L102), [src/core/orchestrator.ts:100-135](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L100-L135), [src/core/orchestrator.ts:173](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L173). `listManaged*` relanzan errores del daemon. `reconcile` concilia todos los runs activos no terminales (`queued`, `running`, `verifying`, `blocked`), y `generateEphemeralSSHKey` se ejecuta dentro del bloque `try`. |
| **M7** | **Corregido** | [src/db/database.ts:6-32](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/database.ts#L6-L32), [src/core/orchestrator.ts:59-77](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L59-L77), [src/core/orchestrator.ts:225-238](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L225-L238). Directorio de base de datos con modo `0700` y ficheros SQLite con modo `0600`. Inyección de credenciales enrutada según el agente con `umask 077` y validación estricta de su código de salida. |
| **M8** | **Corregido** | [tests/integration/secrets-isolation.test.ts:43-162](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/secrets-isolation.test.ts#L43-L162). Se ejecuta el flujo real de `startRun` con credencial y token falsos inyectados por stdin. Se comprueba ausencia de secretos en `inspect`, `docker logs` del daemon, logs de Herdr, `/proc/*/environ`, `/proc/*/cmdline` e historial de la imagen Docker; se comprueba modo 0600 del fichero y borrado completo tras el run. |
| **M9** | **Corregido** | [src/runner/docker-client.ts:377-384](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L377-L384), [tests/integration/reconciliation.test.ts:43-177](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/reconciliation.test.ts#L43-L177). `inspectContainer` y borrado relanzan errores del daemon. La prueba de reconciliación comprueba casos positivos: runs activos y runs en estado `blocked` con contenedores vivos se conservan intactos. |
| **M10** | **Corregido** | [src/db/ticket-repo.ts:30-38](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/db/ticket-repo.ts#L30-L38), [src/server/app.ts:54-82](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/server/app.ts#L54-L82), [src/core/orchestrator.ts:151-157](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L151-L157), [src/core/orchestrator.ts:217-226](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L217-L226). Validación de esquemas, límite de 1MB en payloads JSON (413 si excede, 400 si malformado), 404 en runs inexistentes, 400 ante costes negativos o no finitos, bloqueo de segundo run activo sobre un mismo ticket. **D14**: se crea y conmuta la rama `target_branch` (`feat/<ticket>`) en el clon del contenedor al arrancar el run. |
| **L1** | **Corregido** | [src/core/orchestrator.ts:268-272](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L268-L272). `cancelRun` no sobreescribe estados terminales preexistentes (`failed`, `pr_ready`) y emite el evento `run.state_changed`. |
| **L4** | **Corregido** | [src/runner/docker-client.ts:62-73](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/runner/docker-client.ts#L62-L73). `createNetwork` lanza un error explícito si existe una red previa con el mismo nombre que no pertenece a bond-app. |
| **L5** | **Corregido** | [tests/integration/paid-budget.pending.test.ts:18-26](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/paid-budget.pending.test.ts#L18-L26), [tests/integration/concurrent-logins.pending.test.ts:22-31](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/tests/integration/concurrent-logins.pending.test.ts#L22-L31). Pruebas pendientes configuradas para activarse si `RUN_PAID_TESTS=1` o `RUN_SUBSCRIPTION_TESTS=1`. |
| **L6** | **Corregido** | [src/core/orchestrator.ts:235-238](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p1/src/core/orchestrator.ts#L235-L238). Se verifica que el `exitCode` de `injectStdin` para credenciales de agente sea 0; si falla, se lanza una excepción y se cancela el run. |

---

## 2. Comprobaciones y Resultados

1. **Instalación:**
   - `npm ci --ignore-scripts`: **0 vulnerabilidades**, paquetes limpios.
2. **Chequeo de tipos:**
   - `npm run typecheck`: **0 errores** (`tsc --noEmit` completado limpiamente).
3. **Pruebas unitarias:**
   - `npm test`: **28 pasadas / 0 fallidas / 0 omitidas** (100% verde).
4. **Pruebas de integración en Docker:**
   - `npm run test:integration`: **11 pasadas / 0 fallidas / 2 omitidas** (criterios 3 y 9 omitidos de forma explícita y autorizada para evitar consumo de suscripciones/fondos).
5. **Comprobación de recursos Docker:**
   - `docker ps -a --filter label=bond-app=true`: **Vacío** (0 contenedores residuales).
   - `docker network ls --filter label=bond-app=true`: **Vacío** (0 redes residuales).
   - `manage_task`: **Sin tareas en segundo plano**.

---

## 3. Estado de los Criterios de Aceptación (1–12)

- **Criterio 1 (Ticket con ramas aisladas y límite de coste):** **Cumplido.** Encolado, asignación de target branch (`feat/<ticket>`, D14), persistencia de presupuesto y timeout.
- **Criterio 2 (Máquina de estados):** **Cumplido.** Progresión `ready -> queued -> running -> verifying -> pr_ready`, transiciones a `failed` y `blocked`, rechazo con 400 ante saltos inválidos.
- **Criterio 3 (Límite de presupuesto):** **Lógica cumplida / Run de 0.50 USD pendiente.** Watchdog probado unitariamente y con contenedor real en Docker. El test con agente de pago real queda marcado como pendiente según la instrucción de no gastar saldo.
- **Criterio 4 (Límite de tiempo):** **Cumplido.** El watchdog detecta el vencimiento del tiempo transcurrido desde `started_at`, finaliza el run como `failed (timeout)` y desmantela el contenedor y la red en Docker.
- **Criterio 5 (Cancelación en < 10 s):** **Cumplido.** Medido y verificado en Docker con un tiempo medio de teardown de ~1.2 s (muy por debajo de los 10 s requeridos).
- **Criterio 6 (Reconciliación en arranque):** **Cumplido.** Purga redes y contenedores huérfanos acotados por `instanceId` y marca runs sin contenedor como `failed (orphaned_on_restart)`, preservando runs activos y bloqueados con contenedor vivo.
- **Criterio 7 (Coste acumulado y eventos SSE):** **Cumplido.** Seguimiento y emisión de `run.cost_updated` a través del `EventBus` y streaming SSE autenticado con token.
- **Criterio 8 (Aislamiento de red entre runs):** **Cumplido.** Cada run dispone de su propia red bridge de usuario; el sondeo negativo confirma bloqueo de comunicación entre contenedores (timeout/ininalcanzable con control positivo en la propia IP).
- **Criterio 9 (Tres logins concurrentes):** **Lógica cumplida / Logins reales pendientes.** Verificado el aislamiento entre 3 runs simultáneos y copias de credenciales por stdin. Pendiente de ejecución real para proteger las suscripciones del usuario.
- **Criterio 10 (Aislamiento de secretos):** **Cumplido.** Claves y tokens inyectados exclusivamente por stdin de `docker exec`, con `umask 077` (permisos 0600), ausentes de variables de entorno, argumentos de procesos, `docker inspect`, `docker logs` e historial de la imagen Docker.
- **Criterio 11 (Sin volúmenes compartidos):** **Cumplido.** Comprobado que los contenedores montan 0 volúmenes compartidos (`Mounts.length === 0`).
- **Criterio 12 (Permisos mínimos del contenedor):** **Cumplido.** `--cap-drop=ALL`, adición exclusiva del conjunto mínimo requerido para sshd y entrypoint, `--security-opt=no-new-privileges` y proceso Herdr corriendo bajo el usuario `runner`.

---

## 4. Riesgos y Decisiones Pendientes

1. **P-D9 (Fuente de coste del agente):** Sigue como propuesta abierta en el hub. Se mantiene la ingestión de coste mediante `POST /api/v1/runs/:id/cost` sin asumir proveedor definitivo.
2. **P-D7 (Copia de credenciales por run):** Sigue abierta; la inyección se realiza por stdin hacia los ficheros de configuración del usuario `runner` correspondientes al agente especificado en el ticket.
3. **Dependencia de la imagen base `bond-app-spike:p0`:** Requiere que la imagen esté preconstruida en el daemon local de Docker para ejecutar contenedores.

---

## 5. Commit Realizado

- **SHA:** `74bcf251215ad67a3913331f188c0607a7932502`
- **Mensaje:** `fix(orchestrator): address review round 1 findings and harden security`
- **Trailers:**
  - `Agent: agy`
  - `Decision: D13`
  - `Decision: D14`
- **Rama:** `plan/bond-app-p1` (sin push ni apertura de PR).
