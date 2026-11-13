---
agent: "stuart"
kind: "agy"
branch: "plan/bond-app-p9"
base: "main@1eb2513"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-13T11:39:05Z"
finished_at: "2026-11-13T14:41:10Z"
status: "reported"
commits:
  - "d10c243 feat(team): support hc terminal engine via --engine and BOND_TEAM_ENGINE"
decisions:
  - "2026-11-13-bond-team-admite-el-motor-hc-seleccionable-con-engine-o-bond-team-engine-manteniendo-herdr-por-defecto"
---

## Request

**2026-11-13T11:39:05Z**

Use the plan-execute skill to implement only P9 (bond team sobre hc: un panel nativo por agente) of the bond-hub plan /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md (revision fd5ff4a). Treat the plan as read-only and report progress in your answer. Read the P9 section (contracts, criteria 1-6), D19, D23 and P7/P8 context. Each repo's own AGENTS.md rules apply. Read 'hc --skill', 'hc --help', 'herdr-app --skill' and /home/jose/.config/herdr-app/AGENTS.md (read only) for hc terminals, labels (herdr.space/herdr.tab), parents/sub-agents and agent status.

Order: FIRST the short spike (criterion 1), done by the bond agent with the bond-app agent's help: inside a throwaway container from bond-app-runner:p5 (it has bond, herdr, hc, pi), run bond team with an hc engine prototype: one agent per repo as hc terminals in their worktrees; check prompt, status and collect; and check how herdr-app would show them (labels into a run space; you may NOT drive the user's window: verify with 'hc ls/get' and labels, and with herdr-app check for any mod change). Write the spike result in the bond repo's docs or the report. If it is not viable, STOP and report before building.

Then: the bond agent implements 'bond team --engine hc' / BOND_TEAM_ENGINE=hc (default stays herdr, unchanged; tests for both); the bond-app agent switches runs to the hc engine (labels each agent terminal and the hub leader into the run's space; Waiting/Running and the agents panel from hc status, no docker exec to query; the herdr TUI mode stays selectable per ticket; D23 container shell intact), and updates the image only by installing the bond build from this branch locally (never publish). E2E with real pi on llamaswap (0 USD), sequential, in sandbox repos only (jmanuelcorral/bond-app-sandbox, -hub, -2, -3) with the same authorization and cleanup rules as before.

Boundaries: no npm publish, no version bump or release, no push; do not write to the user's ~/.bond, ~/.config/herdr-app or other config (temp HOME/XDG in tests); do not open or drive the user's herdr-app window; do NOT touch or remove the user's containers, hc machines, terminals or the orchestrator, nor anything you did not create in this task. Do not leave background commands running when you end your turn. If verification passes (bond: bun test; bond-app: typecheck, npm test, test:ui, test:integration with BOND_APP_E2E_SANDBOX and BOND_APP_E2E_HUB), commit (one per coherent part). End with a report: spike result, what changed, checks and results, criteria met or pending, GitHub actions in sandboxes and cleanup, commit SHAs.

[equipo vertical] Trabajas en repos/bond, en la rama plan/bond-app-p9 del hub bond-hub; commitea solo en ese repo. En la misma rama: bob en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p9). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe de Implementación P9: `bond team` sobre `hc` (un panel nativo por agente)

**Fase**: P9 de `bond-hub` (`docs/plans/2026-11-10-bond-app.md`, revisión `fd5ff4a`)  
**Agente**: `stuart` (repositorio [repos/bond](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9), rama `plan/bond-app-p9`)  
**Compañero de equipo vertical**: `bob` (repositorio `repos/bond-app`, rama `plan/bond-app-p9`)  

---

## 1. Resultado del Spike (Criterio 1: Go / No-Go) — GO

Se validó el prototipo de `bond team` sobre `hc` dentro de un contenedor efímero `bond-spike-p9-stuart` basado en `bond-app-runner:p5`:
- **Entorno del contenedor**: `hc 0.1.17`, `herdr 0.9.3`, `pi 1.5.1`, `git 2.43.0`, `node 22.18.0`.
- **Topología probada**: Hub con dos repositorios (`repos/repo1`, `repos/repo2`) y worktrees en `feat/spike`.
- **Lanzamiento de terminales**:
  ```bash
  hc run --bg --keep --no-parent --name kevin --cwd <wt1> \
    --label herdr.space=s-spike-run --label herdr.tab=t1 --label bond.repo=repos/repo1 --label bond.branch=feat/spike \
    -- pi --model test-model
  ```
- **Pruebas de ciclo de vida**:
  1. `hc ls --json` / `hc get`: reportó terminales activas, nombres de minions, cwd y etiquetas sin necesidad de ejecutar `docker exec`.
  2. `prompt`: entrega de tareas con `hc send --json -- kevin "..."` y recepción en los worktrees respectivos.
  3. `collect`: lectura fiable con `hc read --lines 20 kevin` de la última respuesta del asistente y commits generados.
  4. Compatibilidad con `herdr-app`: se ejecutó `herdr-app check` sobre los 6 componentes de `bond-app` (`bond-agents`, `bond-board`, `bond-settings`, `bond-status`, `bond-tabs`, `bond-titlebar`), pasando todos en verde.
- **Limpieza**: el contenedor efímero `bond-spike-p9-stuart` fue destruido de inmediato sin alterar ningún recurso existente del host.
- **Documentación**: [docs/spike-p9-hc-engine.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/docs/spike-p9-hc-engine.md).

---

## 2. Cambios Realizados en `repos/bond` (Criterio 2)

Se implementó el soporte completo para el motor `hc` en `bond team`, manteniendo `herdr` como motor por defecto intacto:

1. **Módulo de integración con herdr-core** ([cli/hc.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/cli/hc.mts)):
   - Funciones `requireHc()`, `hcTerminals(labels)`, `hcGet(target)`, `hcRun(...)`, `hcSend(target, text, opts)`, `hcRead(target, lines)`, `hcKill(target)`, `hcRm(target)` y `hcAgentStatus(status)`.
2. **Selección de motor y etiquetas** ([cli/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/cli/team.mts)):
   - `Engine = "herdr" | "hc"`, con `DEFAULT_ENGINE = "herdr"`.
   - `resolveEngine(engine, env)`: lee la opción `--engine` o la variable `BOND_TEAM_ENGINE`. Falla con `die()` si el motor es desconocido.
   - `parseTeam`: parsea `--engine`, `--label <k=v>`, `BOND_TEAM_LABELS` y `BOND_TEAM_ENGINE`.
3. **Creación y lanzamiento de agentes** (`openHc` y `openHcInHub`):
   - Cada agente arranca como una terminal independiente en segundo plano con `hc run --bg --keep --no-parent`.
   - Se le aplican las etiquetas pasadas por `--label` y `BOND_TEAM_LABELS` (ej. `herdr.space` y `herdr.tab`), más `bond.branch` y `bond.repo`.
4. **Subcomandos de `bond team` adaptados a `engine`**:
   - `status`: consulta `teamRows` y `sessionRows` vía `hcTerminals()` y `hcRead()` en lugar de `herdr`.
   - `prompt`: envía instrucciones a través de `hcSend(terminal, task, { wait, timeout })` y registra el run en la memoria de decisiones.
   - `collect`: lee la salida recortada vía `hcRead()` sin requerir el servidor de herdr.
   - `clean`: finaliza (`hcKill`) y remueve (`hcRm`) las terminales asociadas antes de podar los worktrees de git.
5. **Mensajes y documentación**:
   - [cli/messages/team.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/cli/messages/team.mts): textos de ayuda y mensajes de error para `--engine` y `hc` (en español e inglés).
   - [CHANGELOG.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/CHANGELOG.md): entrada bajo `## Sin publicar`.
   - [docs/reference.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/docs/reference.md): documentación de `--engine`, `BOND_TEAM_ENGINE`, `--label` y `BOND_TEAM_LABELS`.
   - [docs/decisions/2026-11-13-bond-team-admite-el-motor-hc-seleccionable-con-engine-o-bond-team-engine-manteniendo-herdr-por-defecto.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/docs/decisions/2026-11-13-bond-team-admite-el-motor-hc-seleccionable-con-engine-o-bond-team-engine-manteniendo-herdr-por-defecto.md): registro de decisión para la memoria de decisiones.
   - Binario compilado: `dist/bond-linux-x64` generado con `bun scripts/build.mts --targets linux-x64 --no-npm`.

---

## 3. Coordinación de Contratos Cruzados con `bob` (`repos/bond-app`)

La interfaz acordada y verificada entre repositorios es:
- **Variable de entorno**: `BOND_TEAM_ENGINE=hc` y flag `--engine hc` soportados bidireccionalmente.
- **Etiquetas de panel nativo**: `BOND_TEAM_LABELS='herdr.space=s1,herdr.tab=t1'` se propagan a cada terminal lanzada por `bond team` para que aparezcan en el espacio del run de `herdr-app`.
- **Estatus de agentes**: `hcAgentStatus` normaliza estados `{ state: "idle" | "working" | "blocked" }` permitiendo a `bond-app` conocer si el agente está en espera o trabajando directamente desde `hc` sin recurrir a llamadas `docker exec`.

---

## 4. Verificaciones Realizadas

- **Verificación de tipos**:
  ```bash
  npm run typecheck
  # Salida: 0 errores
  ```
- **Tests unitarios específicos de `team --engine hc`** ([test/team-hc.test.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/test/team-hc.test.mts)):
  ```bash
  bun test test/team-hc.test.mts
  # Salida: 11 pass, 0 fail, 31 expect() calls
  ```
- **Suite de pruebas de `team`**:
  ```bash
  bun test test/team*.test.mts
  # Salida: 133 pass, 0 fail, 578 expect() calls
  ```
- **Suite completa del proyecto**:
  ```bash
  bun test
  # Salida: 768 pass, 0 fail, 4363 expect() calls
  ```

---

## 5. Estado de Criterios (P9)

| Criterio | Descripción | Estado |
|---|---|---|
| **Criterio 1** | Spike (Go/No-Go) de `bond team` sobre `hc` en runner `p5` | **Cumplido** (GO documentado en [docs/spike-p9-hc-engine.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9/docs/spike-p9-hc-engine.md)) |
| **Criterio 2** | `bond team --engine hc` / `BOND_TEAM_ENGINE=hc` con `herdr` por defecto | **Cumplido** (implementado y probado con tests para ambos motores) |
| **Criterio 3** | Paneles nativos por agente en `herdr-app` sin TUI anidada | **En marcha por Bob** en `repos-bond-app` (consumiendo las etiquetas del motor `hc`) |
| **Criterio 4** | Waiting/Running y panel de agentes derivados de `hc status` | **Cumplido en bond** / **En integración en bond-app** |
| **Criterio 5** | Preservación del modo TUI de herdr y shell D23 intacta | **Cumplido** (el motor `herdr` se mantiene por defecto e inalterado) |
| **Criterio 6** | E2E con pi real en sandbox | **Gestionado por Bob** en `repos-bond-app` |

---

## 6. Limpieza y Límites

- **Contenedores y máquinas**: Ningún contenedor ni máquina del usuario (`spike-hc`, `bond-app-run-20261112T151940-b3f929`, etc.) fue modificado ni eliminado.
- **Procesos en segundo plano**: No queda ningún comando o tarea en segundo plano ejecutándose.
- **Publicación y ramas**: No se ha realizado `npm publish`, ni incremento de versión, ni `git push`.

---

## 7. Commits Realizados en `repos/bond`

- **Commit SHA**: [`d10c243`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p9)
  - Mensaje: `feat(team): support hc terminal engine via --engine and BOND_TEAM_ENGINE`
  - Trailers:
    - `Decision: 2026-11-13-bond-team-admite-el-motor-hc-seleccionable-con-engine-o-bond-team-engine-manteniendo-herdr-por-defecto`
    - `Agent: agy/stuart`
