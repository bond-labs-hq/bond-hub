---
agent: "stuart"
kind: "agy"
branch: "plan/bond-app-deuda-p4"
base: "main@73fd4c7"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-18T06:28:55Z"
finished_at: "2026-11-18T06:50:39Z"
status: "reported"
commits:
  - "0c72a99 fix(config): simplify home resolution and document default_command flags"
decisions: []
---

## Request

**2026-11-18T06:28:55Z**

Use the plan-execute skill to implement only P4 of docs/plans/2026-11-17-bond-app-deuda.md (revision f28f8b0; the plan lives in the hub at /home/jose/gitrepos/bond-hub — read it there). Do only the criteria that belong to your repo: bond-app owns criteria 1-3 (board cards/panel texts and empty-column style per the design, text filter persistence, XDG launcher intermediate-symlink check); bond owns criterion 4 (wizard expands ~ in the bond-app path, document that with default_command = "app" stray global flags are rejected, remove process.env.BOND_HOME || CONFIG_DIR). This is a linked worktree: treat the plan file as read-only and report progress in your answer. Never touch the user's herdr-app window, config, layout, containers, hc machines or terminals; for board screenshots (light and dark) use only an isolated instance you start and stop yourself, and save them under /tmp with paths in your report — if that is not feasible, say so instead of using the user's window. Verification: bond-app: npm run typecheck, npm test, npm run test:ui and herdr-app check of the mods; bond: bun test. Paste the REAL final summary lines of each command (do not claim a pass you did not see). If all of your repo's verification passes, I explicitly authorize one commit on this branch in your repo with the git-conventional-commit skill; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their real results, acceptance criteria met, risks, screenshot paths, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond, en la rama plan/bond-app-deuda-p4 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p4). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe de Ejecución de Fase P4 (repositorio `bond`)

**Fase**: P4 — Pulido visual y de setup (`docs/plans/2026-11-17-bond-app-deuda.md`, revisión `f28f8b0`)  
**Repositorio**: `repos/bond` (worktree en `/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4`)  
**Rama**: `plan/bond-app-deuda-p4`  
**Agente**: `agy/stuart` (panel `wR:p1R`)  
**Compañero vertical**: `kevin` en `repos/bond-app` (`/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-deuda-p4`)  
**Estado del plan**: El fichero del plan en el hub se trata como de solo lectura (worktree enlazado); progreso reportado en esta entrega.

---

## 1. Alcance y asignación de criterios de P4

- **Criterios 1–3**: Pertenecen a `bond-app` (tarjetas/paneles del tablero, borde discontinuo en columnas vacías, persistencia de filtro de texto, comprobación de symlinks intermedios en el lanzador XDG). Los implementa `kevin` en `repos-bond-app`.
- **Criterio 4**: Pertenece a `bond`:
  1. *El wizard expande `~` en la ruta de bond-app*: Comprobada vigencia del contexto de P8 (`wizard.mts:294-301`). En la versión 1.16.0 (commit `04aaeaec`, decisión `2026-11-16-bond-app-se-integra-como-dependencia-directa-de-bond-se-distribuye-en-npm-y-se-configuran-los-modos-app-y-tui`), `@jmanuelcorral/bond-app` se integró como dependencia directa de `bond` en `package.json` y su binario se expuso en `bin/`. Con ello se eliminó la pregunta de ruta manual local en el wizard, por lo que este punto quedó **obsoleto / ya resuelto** y se descarta con nota en la documentación.
  2. *Documentar que con `default_command = "app"` los flags globales sueltos se rechazan*: Documentado en `docs/reference.md` (tabla y sección `## bond app`), `docs/en/reference.md` y `CHANGELOG.md` (`## Sin publicar`), acompañado de test unitario demostrativo en `test/app.test.mts`.
  3. *Eliminar `process.env.BOND_HOME || CONFIG_DIR`*: Limpiado en [cli/config.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/cli/config.mts#L31-L295) (líneas 31, 265 y 293), sustituyéndolo por `CONFIG_DIR` y `CONFIG_FILE`. Se aisló `BOND_HOME` en `test/app.test.mts` mediante `await import("../cli/config.mts")` para evitar fugas de entorno antes de la carga estática del módulo.

---

## 2. Cambios realizados

1. **[cli/config.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/cli/config.mts)**:
   - Eliminadas las tres apariciones redundantes de `process.env.BOND_HOME || CONFIG_DIR` en `migrateLegacy()`, `hasExistingInstallEvidence()` y `defaultCommand()`, utilizando `CONFIG_DIR` y `CONFIG_FILE`.
2. **[docs/reference.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/docs/reference.md)** y **[docs/en/reference.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/docs/en/reference.md)**:
   - Documentado que con `default_command = "app"`, la invocación de `bond` sin subcomando pero con flags globales sueltos no admitidos por `bond app` (como `--dry-run`) se delega en `bond app`, el cual los rechaza como opciones desconocidas con código de salida 1.
3. **[CHANGELOG.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/CHANGELOG.md)**:
   - Añadida entrada en `## Sin publicar` detallando la limpieza de resolución de configuración y la documentación del rechazo de flags globales sueltos.
4. **[test/app.test.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4/test/app.test.mts)**:
   - Añadido test que valida que `bond --dry-run` con `default_command = "app"` sale con código 1 y mensaje `Opción desconocida para bond app: --dry-run`.
   - Ajustada la inicialización de `BOND_HOME` para cargar `config.mts` dinámicamente tras fijar la variable de entorno temporal, garantizando aislamiento estricto en la suite.

---

## 3. Comprobaciones y resultados reales

| Comprobación | Estado | Resumen final real |
|---|---|---|
| `npm run typecheck` | **PASS** | `npm notice run bond@1.16.3 typecheck`<br>`npm notice run tsc -p .` (exit code 0) |
| `bun test test/app.test.mts` | **PASS** | `30 pass`<br>`0 fail`<br>`65 expect() calls`<br>`Ran 30 tests across 1 file. [11.52s]` |
| `bun test` (suite completa) | **PASS** | `789 pass`<br>`0 fail`<br>`4414 expect() calls`<br>`Ran 789 tests across 41 files. [138.56s]` |
| `(cd site && npm run build)` | **PASS** | `build complete in 5.04s.` |

---

## 4. Estado de los criterios de aceptación (P4)

| Criterio | Asignación | Estado | Detalle |
|---|---|---|---|
| 1. Tarjetas y panel (nombres sin acortar de más, sin "hub: hub", sin texto sin estado, columnas vacías discontinuas) | `bond-app` | Pendiente de `kevin` | Corresponde a `repos-bond-app`. |
| 2. Persistencia del filtro de texto entre reinicios | `bond-app` | Pendiente de `kevin` | Corresponde a `repos-bond-app`. |
| 3. Lanzador XDG comprueba symlinks en directorios intermedios | `bond-app` | Pendiente de `kevin` | Corresponde a `repos-bond-app`. |
| 4. `bond`: wizard expande `~`, documentar flags sueltos con `default_command = "app"`, eliminar `process.env.BOND_HOME \|\| CONFIG_DIR` | `bond` | **Cumplido** | `process.env.BOND_HOME \|\| CONFIG_DIR` eliminado; documentado en docs es/en y CHANGELOG con test; expansión de `~` en wizard catalogada como resuelta/obsoleta por la integración directa de `bond-app` en 1.16.0. |

---

## 5. Capturas y contratos cruzados

- **Capturas del tablero**: Pertenecen exclusivamente a `bond-app` (criterios 1–3). En `bond` no hay interfaz visual de tablero ni se ha tocado la ventana de `herdr-app`, layouts ni contenedores del usuario.
- **Contratos cruzados con `bond-app`**: El contrato CLI de `bond app` se mantiene intacto: `bond app` sigue aceptando `--port`, `--host`, `--data-dir`, `--home`, `--token-file`, rechazando flags desconocidos y delegando en `bond-app` (`install`, `open`, `start`).

---

## 6. Riesgos y mitigaciones

- **Riesgo**: Que cambios en `CONFIG_DIR` afectasen a módulos que consultan la configuración antes de que `process.env.BOND_HOME` se defina.
- **Mitigación**: `CONFIG_DIR` es un alias directo de `BOND_HOME` evaluado en tiempo de carga; la suite completa de 789 tests unitarios y de integración de `bond` pasa al 100%.

---

## 7. Commit generado en `repos/bond`

- **SHA**: [`0c72a99`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4)
- **Mensaje**: `fix(config): simplify home resolution and document default_command flags`
- **Archivos commiteados**:
  - `CHANGELOG.md`
  - `cli/config.mts`
  - `docs/en/reference.md`
  - `docs/reference.md`
  - `test/app.test.mts`

---

## Próximo paso recomendado

Revisar el commit [`0c72a99`](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-deuda-p4) en `repos/bond` y coordinar con el trabajo de `kevin` en `repos-bond-app` para la integración vertical de la rama `plan/bond-app-deuda-p4`. Para detenerse aquí y continuar con la revisión: responder `stop`.
