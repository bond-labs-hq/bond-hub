---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-deuda-p1"
base: "main@fd31384"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T09:27:12Z"
finished_at: "2026-11-17T12:46:02Z"
status: "reported"
commits:
  - "73fd4c7 fix(team): harden hc engine trust, parse order, and unify hc runners"
decisions: []
---

## Request

**2026-11-17T09:27:12Z**

Use the plan-execute skill to implement only P1 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md (hub revision 291ebb8). The plan lives in the hub: treat it as read-only and report progress in your answer. Work only on the criteria that belong to your repo: in bond, criterion 7; in bond-app, criteria 1-6. First confirm that each point still applies in the code and note any already fixed. Verification: bond-app: npm run typecheck, npm test, npm run test:ui, and npm run test:integration with BOND_APP_E2E_SANDBOX=jmanuelcorral/bond-app-sandbox and BOND_APP_E2E_HUB=jmanuelcorral/bond-app-sandbox-hub (sequential; sandbox repos only; clean up what you create); bond: bun test. Do not touch the user's containers, hc machines, terminals, herdr-app window or config, nor anything you did not create; do not leave background commands running. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond, en la rama plan/bond-app-deuda-p1 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p1). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Informe de ejecución: Fase P1 (repo `bond`)

- **Plan**: [/home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md](file:///home/jose/gitrepos/bond-hub/docs/plans/2026-11-17-bond-app-deuda.md) (revisión de hub `291ebb8`, sólo lectura).
- **Repo y rama**: `repos/bond` (`/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1`), rama `plan/bond-app-deuda-p1`.
- **Alcance asignado en este repo**: Criterio 7 (los criterios 1–6 corresponden a `bond-app`, implementados por stuart).

---

### Confirmación de vigencia inicial

Se revisó el código base de `bond` antes de realizar cambios:
1. **Herencia de confianza en `hc`**: Tanto en `openHc` como en `openHcInHub` se pasaba incondicionalmente `true` (`vouched=true`) a `inheritTrust`, a diferencia de la ruta `herdr` que evalúa `!!orchestrator`. *(Vigente en el código base)*.
2. **`hc()` parseo de stderr en éxito**: En [cli/hc.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/hc.mts#L30), `JSON.parse(r.stdout || r.stderr || "{}")` intentaba parsear `stderr` si `stdout` venía vacío aun con exit code 0. *(Vigente en el código base)*.
3. **Orden de `requireHerdr`**: En `create()` ([cli/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/team.mts#L134)), `parseTeam(args)` se ejecutaba antes de comprobar si Herdr o hc estaban instalados, por lo que invocar `bond team` sin argumentos producía un error de sintaxis/ramas en lugar de avisar de la falta del ejecutable. *(Vigente en el código base)*.
4. **Duplicación de `openHc` y `openHcInHub`**: 45 líneas de inicialización de worktrees, cálculo de confianza y llamada a `hcRun` estaban duplicadas entre ambas funciones. *(Vigente en el código base)*.

---

### Qué cambió

1. **[cli/hc.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/hc.mts#L30)**:
   - Se ajustó el parseo de JSON: si `r.status === 0`, únicamente se evalúa `r.stdout || "{}"`, sin tocar `r.stderr`. Cuando `r.status !== 0`, se parsea `r.stderr || r.stdout || "{}"` para extraer `{ error: { kind, message } }`.
2. **[cli/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/team.mts)**:
   - Se añadió la función `extractEngine(args, env)` para inspeccionar `--engine` o `BOND_TEAM_ENGINE` antes de parsear la totalidad de los argumentos (respetando `--` como fin de opciones de bond).
   - En `create(args)` se ejecuta `requireHerdr()` o `requireHc()` antes de `parseTeam(args)`, restaurando el orden correcto de reporte de errores.
   - Se unificó el bucle de preparación de worktrees, herencia de confianza y arranque de terminales en la función auxiliar `runHcPlan(root, plan, o)`.
   - La herencia de confianza bajo el motor `hc` ahora sigue la misma regla que la ruta `herdr`: `!!orchestrator` (requiere estar dentro de Herdr y que el agente llamador confíe en la raíz).
   - `openHc` y `openHcInHub` ahora comparten `runHcPlan` y solo conservan su formateo visual/logos de cabecera y pie.
3. **[test/team-hc.test.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/test/team-hc.test.mts)**:
   - Tests añadidos para `extractEngine` (valores por defecto, flag vs env, y respeto al separador `--`).
   - Tests para `hc()` comprobando que en exit code 0 no parsea `stderr` como JSON (incluso si `stdout` es vacío o `stderr` no es JSON), y que en fallo extrae `kind`, `code` y `message`.
   - Tests de orden de validación comprobando que `team()` sin ejecutables en PATH reporta antes la falta de Herdr o hc que la falta de ramas.
   - Tests de herencia de confianza comprobando que fuera de Herdr sin orquestador, `vouched` es false y no hereda confianza si el checkout no la tiene.
4. **[CHANGELOG.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/CHANGELOG.md#L3-L6)**:
   - Se añadió la sección `## Sin publicar` documentando las mejoras en el motor `hc`, parseo y orden de comprobación.

---

### Verificación y resultados

- **`npm run typecheck`**: Pasó limpio sin errores de tipos TypeScript (`tsc -p .`).
- **`bun test test/team-hc.test.mts`**: **18 pass, 0 fail** (48 expect calls).
- **`bun test` (suite completa)**: **788 pass, 0 fail** en 41 archivos (4412 expect calls).

---

### Criterios de aceptación cumplidos

| Criterio | Estado | Evidencia |
| --- | --- | --- |
| 7.1 Confianza heredada en motor `hc` sigue `!!orchestrator` | **Cumplido** | [cli/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/team.mts#L527) y test en `test/team-hc.test.mts` |
| 7.2 `hc()` no parsea stderr como JSON en éxito | **Cumplido** | [cli/hc.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/hc.mts#L30) y tests dedicados |
| 7.3 Error de `requireHerdr` antes que el de parseo | **Cumplido** | `extractEngine` en [cli/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p1/cli/team.mts#L145) y tests end-to-end |
| 7.4 `openHc`/`openHcInHub` comparten el cuerpo común | **Cumplido** | Helper `runHcPlan` reutilizado por ambas funciones |
| 7.5 Tests existentes en verde | **Cumplido** | `bun test`: 788 tests superados, 0 fallos |

---

### Integración vertical con `bond-app` (stuart)

- **Contratos y CLI**: Los comandos `bond team --engine hc` y sus subcomandos mantienen intacta su interfaz y formato JSON para que `bond-app` (y en particular `hub-session.ts`, `orchestrator.ts` y `hc-client.ts`) puedan consumir y reutilizar terminales sin cambios incompatibles.
- **Labels y metadatos**: Las etiquetas asignadas a las terminales (`bond.branch`, `bond.repo`) y los argumentos de agente se preservan de forma idéntica en `runHcPlan`.

---

### Riesgos y mitigaciones

- **Confianza de agentes en entornos desatendidos**: Al no forzar `vouched=true` arbitrariamente, los agentes en terminales nativas respetan fielmente si el orquestador confía en el proyecto principal antes de heredar permisos.
- **Entorno del sistema sin alterar**: No se manipularon contenedores, terminales ni procesos del usuario; no quedan tareas en segundo plano.

---

### Commit realizado

Con la autorización explícita previa:
- **Commit SHA**: `73fd4c7`
- **Mensaje**: `fix(team): harden hc engine trust, parse order, and unify hc runners` (con trailer `Agent: agy/kevin`)
