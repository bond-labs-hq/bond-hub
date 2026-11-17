---
agent: "stuart"
kind: "agy"
branch: "plan/bond-app-deuda-p1"
base: "main@28a594e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T09:27:12Z"
finished_at: "2026-11-17T12:46:01Z"
status: "reported"
commits:
  - "502ff89 fix(team): optimize hc queries, isolate errors, and prevent races"
  - "7e96390 fix(team): match bond team argv elements and fail open on docker error"
decisions: []
---

## Request

**2026-11-17T09:27:12Z**

Use the plan-execute skill to implement only P1 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md (hub revision 291ebb8). The plan lives in the hub: treat it as read-only and report progress in your answer. Work only on the criteria that belong to your repo: in bond, criterion 7; in bond-app, criteria 1-6. First confirm that each point still applies in the code and note any already fixed. Verification: bond-app: npm run typecheck, npm test, npm run test:ui, and npm run test:integration with BOND_APP_E2E_SANDBOX=jmanuelcorral/bond-app-sandbox and BOND_APP_E2E_HUB=jmanuelcorral/bond-app-sandbox-hub (sequential; sandbox repos only; clean up what you create); bond: bun test. Do not touch the user's containers, hc machines, terminals, herdr-app window or config, nor anything you did not create; do not leave background commands running. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-deuda-p1 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Informe de Corrección P1 (Revisión Round 1)

Se ha subsanado el hallazgo **A-1** y explicitado el diseño de **M-2** en `repos/bond-app`, manteniendo compatibilidad total entre repositorios.

---

### 1. Cambios Realizados

- **A-1 (Corrección de falso positivo en `isTeamCommandRunning`)**:
  - En [`src/core/hub-session.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p1/src/core/hub-session.ts): se eliminó `pgrep -f "[b]ond team"`, el cual hacía match con el proceso del líder de orquestación (cuyo argv lleva el prompt con la instrucción textual `bond team`).
  - Ahora se escanea `/proc/*/cmdline` analizando los elementos de `argv` de forma aislada: comprueba si algún `argv[i]` tiene nombre base `bond` (o variantes `bond.js`/`bond.mjs`) seguido inmediatamente de `argv[i+1] === 'team'`, o nombre base `bond-team`.
  - Se exporta la función pura [`isBondTeamArgv`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p1/src/core/hub-session.ts#L852-L863).
- **M-2 (Fail-open documentado y probado)**:
  - Si `docker.exec` falla por timeout o error de daemon, `isTeamCommandRunning` captura la excepción y retorna `false` (fail-open) para no bloquear el arranque ni suprimir recuperaciones. Se documentó explícitamente en el código.
- **Tests añadidos en [`tests/unit/p1-debt.test.ts`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p1/tests/unit/p1-debt.test.ts#L393-L442)**:
  - Test unitario que modela el argv del líder con el texto del prompt completo demostrando que **no** coincide (`isBondTeamArgv === false`), junto con casos positivos reales (`bond team`, `node /path/to/bond team`, `bond-team`).
  - Test unitario que valida el comportamiento fail-open cuando `docker.exec` rechaza con error/timeout.
  - Actualización de los mocks de proceso en los tests de concurrencia para usar la nueva detección.

---

### 2. Notas sobre Hallazgos Menores (Bajos 1 y 6)

- **Bajo 1 (`bond/cli/team.mts:518`)**: En `bond`, la unificación de `openHc`/`openHcInHub` en `runHcPlan` pasa a usar `item.base ?? o.base ?? "HEAD"`, permitiendo que un `--base` explícito del invocante aplique a los worktrees de hub. Es una unificación coherente con el comportamiento esperado de CLI.
- **Bajo 6 (Criterio 5 en `bond-app`)**: El selector «Motor de equipo» se oculta cuando `mode === 'repo'`, pero se mantiene en `mode === 'hub'` y `mode === 'list'`. Esto es intencional y coherente con el modelo, ya que los tickets de lista de repositorios crean un hub con equipo de agentes en paralelo.

---

### 3. Verificaciones Ejecutadas

- **Typecheck**: `npm run typecheck` → **0 errores**.
- **Tests unitarios**: `npm test` → **168/168 pasados (43 suites), 0 fallos**.
- **Tests de UI**: `npm run test:ui` → **47/47 pasados (7 suites), 0 fallos** (incluye `herdr-app check`).
- **Tests de integración E2E**: `BOND_APP_E2E_SANDBOX=jmanuelcorral/bond-app-sandbox BOND_APP_E2E_HUB=jmanuelcorral/bond-app-sandbox-hub npm run test:integration` → **37 pasados, 0 fallos, 2 omitidos** (limpieza completa, solo persiste el contenedor previo del usuario).

---

### 4. Commit Registrado

- **Commit SHA**: `7e96390`
- **Mensaje**:
  ```text
  fix(team): match bond team argv elements and fail open on docker error

  - Scan /proc/<pid>/cmdline and match on exact argv elements instead of
    free command line substrings, preventing false positive matches with
    the hub leader's prompt text (A-1)
  - Make fail-open explicit when docker exec throws or times out (M-2)
  - Add unit tests modeling leader argv with prompt vs real bond team argv
    and fail-open behavior

  Agent: agy
  ```

No se ha hecho push ni abierto PR; el repositorio queda limpio y listo para re-evaluación en round 2.
