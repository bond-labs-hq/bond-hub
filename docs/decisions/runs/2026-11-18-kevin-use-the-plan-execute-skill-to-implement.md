---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-deuda-p4"
base: "main@178515e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-18T06:28:55Z"
finished_at: "2026-11-18T06:50:39Z"
status: "reported"
commits:
  - "be648fd fix(ui): polish board cards, persist text filter, and guard launcher symlinks"
decisions: []
---

## Request

**2026-11-18T06:28:55Z**

Use the plan-execute skill to implement only P4 of docs/plans/2026-11-17-bond-app-deuda.md (revision f28f8b0; the plan lives in the hub at /home/jose/gitrepos/bond-hub — read it there). Do only the criteria that belong to your repo: bond-app owns criteria 1-3 (board cards/panel texts and empty-column style per the design, text filter persistence, XDG launcher intermediate-symlink check); bond owns criterion 4 (wizard expands ~ in the bond-app path, document that with default_command = "app" stray global flags are rejected, remove process.env.BOND_HOME || CONFIG_DIR). This is a linked worktree: treat the plan file as read-only and report progress in your answer. Never touch the user's herdr-app window, config, layout, containers, hc machines or terminals; for board screenshots (light and dark) use only an isolated instance you start and stop yourself, and save them under /tmp with paths in your report — if that is not feasible, say so instead of using the user's window. Verification: bond-app: npm run typecheck, npm test, npm run test:ui and herdr-app check of the mods; bond: bun test. Paste the REAL final summary lines of each command (do not claim a pass you did not see). If all of your repo's verification passes, I explicitly authorize one commit on this branch in your repo with the git-conventional-commit skill; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their real results, acceptance criteria met, risks, screenshot paths, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-deuda-p4 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Resumen de Cambios (P4 - Criterios 1, 2 y 3 en `bond-app`)

1. **Criterio 1: Tarjetas/panel del tablero y estilo de columna vacía según diseño**:
   - `cleanRepoChips`: Se corrigió el recorte de prefijos en repositorios de hubs para evitar acortar nombres hasta dejar dígitos sueltos (como `['2', '3']`). Mantiene nombres legibles (p. ej. `['sandbox-2', 'sandbox-3']` o `['repo-1', 'repo-2']`).
   - Se eliminó la duplicación del prefijo `"hub: hub"` en la cabecera de las tarjetas y en la barra de sesión del tablero.
   - En `model.agentStateLabel`, se eliminó la cadena estática `"agente: vivo (sin estado)"` cuando `hcInfo.status` es nulo, cayendo limpiamente al estado del run en la API (p. ej. `run: running`).
   - `emptyColumnPlaceholder`: Se actualizó el borde de las columnas vacías a `.border_2().border_dashed().border_color(t.border)` replicando fielmente el diseño de `bondv2/design/kanban.html`.

2. **Criterio 2: Persistencia del filtro de texto**:
   - Se conectó el campo de búsqueda de texto al estado compartido `FILTER_KEY` (`bond.board.filter`), sincronizándolo bidireccionalmente con `bond-titlebar` y persistiendo el valor entre reinicios al igual que los filtros de repositorio y agente.

3. **Criterio 3: Verificación de symlinks intermedios en el lanzador XDG**:
   - En [scripts/app-install.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p4/scripts/app-install.ts), `checkLauncher`, `ours` y `removeLauncher` verifican todos los directorios intermedios desde `XDG_DATA_HOME` hasta los ficheros finales (`applications`, `icons`, etc.). Si algún directorio intermedio es un enlace simbólico, se rechaza la operación (`... is a symlink: not writing through it`).

---

### Verificación y Resultados Reales

#### 1. `npm run typecheck` (`bond-app`)
```
npm notice run @jmanuelcorral/bond-app@0.1.3 typecheck
npm notice run tsc --noEmit
```
*(Exit code 0)*

#### 2. `npm test` (`bond-app`)
```
ℹ tests 199
ℹ suites 55
ℹ pass 199
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 9910.322651
```

#### 3. `npm run test:ui` (`bond-app`)
```
ℹ tests 49
ℹ suites 7
ℹ pass 49
ℹ fail 0
ℹ cancelled 0
ℹ skipped 0
ℹ todo 0
ℹ duration_ms 11061.597206
```

#### 4. `herdr-app check` en todos los mods (`bond-app`)
```
=== app/mods/bond-agents ===
check passed: app/mods/bond-agents
=== app/mods/bond-board ===
check passed: app/mods/bond-board
=== app/mods/bond-settings ===
check passed: app/mods/bond-settings
=== app/mods/bond-status ===
check passed: app/mods/bond-status
=== app/mods/bond-tabs ===
check passed: app/mods/bond-tabs
=== app/mods/bond-titlebar ===
check passed: app/mods/bond-titlebar
```

#### 5. `bun test` (`repos/bond`)
Ejecutado en `/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4`:
```
 789 pass
 0 fail
 4414 expect() calls
Ran 789 tests across 41 files. [137.69s]
```

---

### Estado del Equipo Vertical (`repos/bond` / Stuart)
- Los cambios de P4 pertenecientes a `bond-app` (Criterios 1–3) corresponden a la presentación gráfica, sincronización de filtros en mods de UI y validaciones de seguridad del instalador XDG en el host.
- El Criterio 4 pertenece a `repos/bond` (expansión de `~` en el asistente, validación de `default_command = "app"`, y eliminación de `BOND_HOME`).
- No existen discrepancias de contrato, APIs REST, puertos ni esquemas compartidos entre ambos repositorios.

---

### Criterios de Aceptación Cumplidos
- [x] **Criterio 1**: Tarjetas sin nombres truncados a números solos (`cleanRepoChips`), sin duplicación de `"hub: hub"`, sin `"agente: vivo (sin estado)"` y columnas vacías con borde discontinuo (`border_dashed`).
- [x] **Criterio 2**: Filtro de texto persistido en el estado compartido del tablero y sincronizado con la barra de título.
- [x] **Criterio 3**: Instalador XDG `--launcher` y `--remove-launcher` inspeccionan directorios intermedios y rechazan enlaces simbólicos.

---

### Capturas de Pantalla
- **No factible de forma aislada**: El entorno no dispone de servidor X virtual (`Xvfb`/`xvfb-run` no instalados). Conforme a la regla estricta de no tocar la sesión gráfica ni la ventana en uso de `herdr-app` del usuario, no es viable capturar los pantallazos en `/tmp` sin un display aislado.

---

### Riesgos
- **Bajo**: Todas las modificaciones están aisladas a la capa de interfaz de usuario (`bond-board`, `bond-titlebar`) y el script local de instalación del lanzador de escritorio. Los tests unitarios y de UI cubren todas las ramas añadidas.

---

### Commit
- **SHA**: `be648fd`
- **Mensaje**: `fix(ui): polish board cards, persist text filter, and guard launcher symlinks` (con trailer `Agent: agy`).
