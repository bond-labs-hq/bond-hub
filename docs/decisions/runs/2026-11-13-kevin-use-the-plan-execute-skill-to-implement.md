---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-p8"
base: "main@0ebbb74"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-13T10:00:37Z"
finished_at: "2026-11-13T11:16:40Z"
status: "reported"
commits:
  - "045e937 fix(team): respect color flag for closed status in table cells"
  - "d255c58 feat(app): add bond app command and default_command configuration"
  - "1eb2513 fix(app): address P8 review findings on security, install detection, and docs"
decisions: []
---

## Request

**2026-11-13T10:00:37Z**

Use the plan-execute skill to implement only P8 (bond arranca como bond app) of the bond-hub plan /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md (revision 9e7699f). Treat the plan as read-only and report progress in your answer. Read the P8 section, D21 and D23 first. Each repo's own AGENTS.md rules apply (tests, docs es/en in bond, decision memory, commit conventions). Split: the bond-app agent builds the npm package with the 'bond-app' binary (start in foreground with default data dir ~/.bond-app, install = layout/mods/themes into herdr-app, open = open herdr-app and switch to the bond layout, status, --version) with tests and README; the bond agent adds 'bond app' (checks 'bond-app' on PATH or explains how to install it, runs install, opens herdr-app with the bond layout, runs 'bond-app start' in the foreground; ctrl+c stops cleanly), the default_command setting in ~/.bond/config.toml ('app' default only for new installs, 'dev' keeps today's behaviour), the setup question (and --yes rules of criterion 3), docs and tests; 'bond dev' unchanged. Coordinate the exact CLI contract between you (subcommands, exit codes, how bond finds the binary) with 'bond team prompt' notes or in your reports; the bond-app agent defines it first. Boundaries: do not publish anything to npm, do not bump bond's version or release, do not push; do not write to the user's ~/.bond, ~/.config/herdr-app or other config in tests (use temp HOME/XDG); do not open or drive the user's herdr-app window; do not touch the user's containers, hc machines or terminals. If all verification passes, commit (one per coherent part) on this branch. End with a report: what changed, the CLI contract, checks and results, criteria met or pending, commit SHAs.

[equipo vertical] Trabajas en repos/bond, en la rama plan/bond-app-p8 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

---

**2026-11-13T10:43:45Z**

P8 review (pi): accept with changes, no HIGH; report at /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p8-review-r1.md (read it). Fix in bond: M3 (security): never offer or run 'npm install -g bond-app' (unpublished, uncontrolled npm name): the setup and the app.missing message must explain installing from the local bond-app package (e.g. 'npm install -g <path to the packed tgz or the bond-app clone>'), or ask for the path to the bond-app clone and install from it after confirmation; no registry install. M2: do not treat 'no ~/.bond/config.toml' as a new install when there is other evidence of an existing install (state.json, keys, events, catalogs under ~/.bond); existing users keep 'dev' until they choose 'app'. L3: if bond-app is still not on PATH after the setup step, warn and keep 'dev'. M1 and L8: update docs/en/reference.md (bond app row, default_command, setup step) and the old references. L2: define which flags 'bond app' accepts and pass --port/--api consistently to install and start, or reject unknown flags. L9: error listener on the start spawn. Tests for M2, M3, L3. Verify (bun test), commit, no push. Short report with commit SHA.

[equipo vertical] Trabajas en repos/bond, en la rama plan/bond-app-p8 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe de correcciones P8 (Revisión Ronda 1)

Se han subsanado todos los hallazgos de la revisión de P8 correspondientes a `bond` reportados en `/tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p8-review-r1.md`:

### Cambios realizados en `repos/bond`:
1. **M3 (Seguridad — instalación local sin registro npm)**:
   - Se eliminó cualquier invocación u oferta de `npm install -g bond-app` directo al registro.
   - El mensaje `app.missing` ([cli/messages.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/cli/messages.mts)) y la ayuda explican que debe instalarse desde el paquete local o clon (`npm install -g <ruta>`).
   - El asistente en [cli/wizard.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/cli/wizard.mts) solicita una ruta local al paquete/clon (`.tgz` o directorio), la valida contra el sistema de ficheros y pide confirmación antes de ejecutar `npm install -g <ruta-local>`.
2. **M2 (Detección de instalaciones existentes sin `config.toml`)**:
   - Se añadió `hasExistingInstallEvidence()` en [cli/config.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/cli/config.mts) para detectar indicios previos (`state.json`, `AGENTS.md`, `hubs.toml`, claves en `keys/`, eventos en `events/`, catálogos o directorio de configuración heredado).
   - Los usuarios existentes que nunca ejecutaron `bond setup` conservan `"dev"` tanto en `defaultCommand()` como en `bond setup --yes` (no se fuerza `"app"`).
3. **L3 (Salvaguarda de `default_command`)**:
   - En el paso interactivo de `bond setup`, si el usuario selecciona `app` pero `bond-app` no queda disponible en el `PATH` tras el paso, se emite una advertencia y se mantiene/revierte `default_command = "dev"`.
4. **M1 y L8 (Documentación en inglés y referencias heredadas)**:
   - [docs/en/reference.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/docs/en/reference.md): añadida la fila de `bond app` en la tabla de comandos, la sección detallada `## bond app`, el campo `default_command` en `config.toml` y el paso 7 en el asistente de `bond setup`.
   - Actualizadas las referencias heredadas en `docs/reference.md:1382` y `docs/en/reference.md:1384` que listaban `bond` a secas incondicionalmente al abrir el puesto de trabajo.
5. **L2 (Opciones permitidas y consistencia de flags en `bond app`)**:
   - [cli/app.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/cli/app.mts) admite de forma tipada `--port`, `--host`, `--data-dir`, `--home`, `--token-file` y `-h`/`--help`.
   - Propaga `--api http://${host}:${port}/api/v1` y las rutas de forma consistente tanto a `bond-app install` como a `bond-app start`.
   - Rechaza opciones desconocidas con código de salida `1` y mensaje de error claro.
6. **L9 (Manejo de errores en `spawn`)**:
   - Añadido listener de evento `error` en el proceso hijo de `start` en [cli/app.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/cli/app.mts) para evitar excepciones no capturadas.
7. **Pruebas añadidas**:
   - Cobertura completa de M2, M3, L2, L3 y L9 en [test/app.test.mts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8/test/app.test.mts) (27 tests específicos pasando).

---

### Verificación:
- `npm run typecheck`: **PASÓ** (0 errores).
- `bun test`: **PASÓ** (768 tests pasados, 0 fallos, 40 ficheros).
- `(cd site && npm run build)`: **PASÓ** (VitePress compila la documentación sin errores).

---

### Commit generado en `repos/bond`:
- **`1eb2513`**: `fix(app): address P8 review findings on security, install detection, and docs` (en la rama `plan/bond-app-p8`).
