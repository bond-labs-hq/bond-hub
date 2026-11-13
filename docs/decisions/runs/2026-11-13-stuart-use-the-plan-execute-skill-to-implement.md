---
agent: "stuart"
kind: "agy"
branch: "plan/bond-app-p8"
base: "main@41747ad"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-13T10:00:37Z"
finished_at: "2026-11-13T11:16:40Z"
status: "reported"
commits:
  - "d60e1b6 feat(cli): add bond-app binary and npm package for bond app startup"
  - "d80601f fix(cli): address review findings for CLI tests, node engines and shutdown"
decisions:
  - "2026-11-13-contrato-cli-de-bond-app-y-paquete-npm-para-el-arranque-desde-bond-app"
---

## Request

**2026-11-13T10:00:37Z**

Use the plan-execute skill to implement only P8 (bond arranca como bond app) of the bond-hub plan /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md (revision 9e7699f). Treat the plan as read-only and report progress in your answer. Read the P8 section, D21 and D23 first. Each repo's own AGENTS.md rules apply (tests, docs es/en in bond, decision memory, commit conventions). Split: the bond-app agent builds the npm package with the 'bond-app' binary (start in foreground with default data dir ~/.bond-app, install = layout/mods/themes into herdr-app, open = open herdr-app and switch to the bond layout, status, --version) with tests and README; the bond agent adds 'bond app' (checks 'bond-app' on PATH or explains how to install it, runs install, opens herdr-app with the bond layout, runs 'bond-app start' in the foreground; ctrl+c stops cleanly), the default_command setting in ~/.bond/config.toml ('app' default only for new installs, 'dev' keeps today's behaviour), the setup question (and --yes rules of criterion 3), docs and tests; 'bond dev' unchanged. Coordinate the exact CLI contract between you (subcommands, exit codes, how bond finds the binary) with 'bond team prompt' notes or in your reports; the bond-app agent defines it first. Boundaries: do not publish anything to npm, do not bump bond's version or release, do not push; do not write to the user's ~/.bond, ~/.config/herdr-app or other config in tests (use temp HOME/XDG); do not open or drive the user's herdr-app window; do not touch the user's containers, hc machines or terminals. If all verification passes, commit (one per coherent part) on this branch. End with a report: what changed, the CLI contract, checks and results, criteria met or pending, commit SHAs.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p8 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

---

**2026-11-13T10:43:46Z**

P8 review (pi): accept with changes, no HIGH; report at /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p8-review-r1.md (read it). Fix in bond-app: M4: tests/unit/cli.test.ts must never touch real user state: run 'install --remove-launcher' and all CLI tests with temp HOME/XDG_DATA_HOME/HERDR_APP_HOME; the 'start' test must not require Docker in npm test (stub the orchestrator bootstrap or move it to test:integration). L1: add engines (node >= 22.15) and silence or avoid the ExperimentalWarning on every start if possible. L5: do not hardcode the version in tests; avoid fixed ports (use port 0 or a free-port helper). L6/L7: register signal handlers before bootstrap and catch errors in shutdown. M3 context: the bond agent will tell users to install from the local package; make sure 'npm pack' of this repo produces an installable tgz and document the exact command in the README. Verify (typecheck, npm test, test:ui), commit, no push. Short report with commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p8 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond (/home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond/plan-bond-app-p8). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

### Informe de correcciones de la revisión R1 (P8 en `bond-app`)

Se han aplicado y verificado todas las observaciones indicadas en el informe de revisión `/tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p8-review-r1.md`:

---

### Cambios realizados

1. **M4 (Aislamiento de estado y división unitaria/integración):**
   - En [tests/unit/cli.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/tests/unit/cli.test.ts), todas las invocaciones al binario (`runBin`) se aíslan con `HOME`, `XDG_DATA_HOME` y `HERDR_APP_HOME` apuntando a directorios temporales desechables dentro de `/tmp/`.
   - La prueba de `install --remove-launcher` corre en este entorno aislado sin tocar la configuración real del usuario.
   - La prueba unitaria de `handleStart` desacopla el bootstrap real permitiendo inyectar un bootstrap simulado en [src/cli.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/src/cli.ts), por lo que `npm test` no requiere Docker ni servicios externos.
   - La prueba de arranque real del binario completo con orquestador y Docker se ha trasladado a [tests/integration/cli-start.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/tests/integration/cli-start.test.ts).

2. **L1 (Motores de Node y supresión de `ExperimentalWarning`):**
   - Se añadió `"engines": { "node": ">=22.15.0" }` en [package.json](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/package.json).
   - En [bin/bond-app.js](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/bin/bond-app.js), se filtra selectivamente el aviso `ExperimentalWarning: Type Stripping is an experimental feature` para evitar ruido en cada ejecución del CLI cuando se instala globalmente.

3. **L5 (Versión dinámica y puertos dinámicos):**
   - En [tests/unit/cli.test.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/tests/unit/cli.test.ts), la versión esperada se lee directamente del `package.json` en lugar de codificar `0.1.0`.
   - Todas las pruebas de puertos caídos o libres usan un helper `getFreePort()` que enlaza temporalmente al puerto 0 para evitar conflictos con puertos fijos.

4. **L6 / L7 (Manejo de señales y captura de errores en parada):**
   - En [src/cli.ts](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/src/cli.ts#L240-L285), los manejadores de `SIGINT` y `SIGTERM` se registran **antes** de lanzar la promesa de `bootstrapFn`.
   - Si se recibe una señal antes de que el bootstrap concluya, la rutina espera su resolución para garantizar que `server` y `orchestrator` se detengan limpiamente.
   - El cierre de `server.close()` y `orchestrator.stop()` se envuelve en bloques `try/catch` para evitar rechazos de promesas no controlados, desregistrando los listeners al terminar.

5. **M3 (Empaquetado e instalación local documentados):**
   - Se verificó que `npm pack` genera el tarball instalable `bond-app-0.1.0.tgz` y se probó su instalación global (`npm install -g`) en prefijo temporal.
   - En [README.md](file:///home/jose/.herdr/worktrees/bond-hub-0d40de1/repos-bond-app/plan-bond-app-p8/README.md#L147-L152) se documentó el comando exacto para construir e instalar desde el paquete local:
     ```sh
     npm pack
     npm install -g ./bond-app-0.1.0.tgz
     ```

---

### Verificaciones

- `npm run typecheck`: OK (0 errores)
- `npm test`: OK (146 tests unitarios superados, 0 fallos, sin dependencia de Docker)
- `npm run test:ui`: OK (47 tests superados, 0 fallos)
- `npm run test:integration`: OK (25 tests de integración superados, 2 skipped, 0 fallos — incluyendo `tests/integration/cli-start.test.ts` con Docker y parada en SIGINT)

---

### Commit

- **SHA:** `d80601f` (`d80601f91f06433a7ae3d9c0a506223e3b8e1e05`)
- **Mensaje:** `fix(cli): address review findings for CLI tests, node engines and shutdown`
- **Trailers:**
  - `Agent: agy/stuart`
  - `Decision: 2026-11-13-contrato-cli-de-bond-app-y-paquete-npm-para-el-arranque-desde-bond-app`
