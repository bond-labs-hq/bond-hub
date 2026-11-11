---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-p2"
base: "main@ccc234e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-10T18:57:18Z"
finished_at: "2026-11-10T19:16:50Z"
status: "reported"
commits:
  - "c667bcd feat(P2): serve the kanban board from the orchestrator origin"
  - "b54dd1c fix(P2): close review round 1 findings on board serving and rebuild"
decisions:
  - "2026-11-10-bond-app-la-pasada-periodica-termina-runs-con-el-contenedor-muerto-n-1"
  - "2026-11-10-bond-app-forma-de-servir-el-tablero-inyeccion-del-token-csp-con-nonce-endpoint-de-rebuild"
---

## Request

**2026-11-10T18:57:18Z**

P2 review round 1 (claude sonnet, static review of c667bcd): verdict REJECT until H1 is fixed, then accept with changes. Full review: /tmp/claude-1000/-home-jose-gitrepos-bond-hub/10322300-da60-45ba-93db-039385af265e/scratchpad/p2-review-r1.md (read-only). Under the stop rule D16, fix only these, nothing else: H1: the boardOrigin CORS block in src/server/app.ts runs before the board routes, so a page on http://localhost:5173 (Vite's default port) can read / and the token. Under D17 the board is same-origin: remove boardOrigin and its CORS block entirely (config, env var, docs), and add a test that sends Origin set to the old default and to another origin to /, /board.js and the API, and asserts no Access-Control-* headers. L2 (security): inject the token with a function replacer, not a string replacement, and escape < as \u003c so a custom BOND_APP_AUTH_TOKEN cannot break out of the script; add a test with a token containing $& and </script>. M3: the Attach command must work as copied: herdr --remote needs the run's key, so show a command that uses the key file path for herdr (for example an ssh config stanza or env with IdentityFile, whatever herdr --remote really accepts: check herdr --help and spike/RESULTADO.md, which attached with the run key via an isolated ssh_config); quote the path safely; add a test of the built command. M4: Rebuild must really pick up new versions and work on this machine: set DOCKER_BUILDKIT=0 as P0 did, use --pull, accept optional version overrides (bond, herdr, pi) validated against ^[A-Za-z0-9._-]+$ and passed as --build-arg, add a build timeout, return 409 on a concurrent rebuild and do not put docker stderr in the HTTP response; test the real function with a fake execFile, not a stub. Also, user decision D18 (already recorded in the hub, do not record it again): bond-app assumes a single-user machine; document that assumption in README and AGENTS.md of bond-app. Your proposed decision about how the board is served: update it to reflect the removal of boardOrigin and leave it proposed for the user. M2 and the other lows stay as known debt: do not work on them. Same limits as before. Run npm run typecheck && npm test && npm run test:integration && npm run test:ui (do not run a real docker build in tests) and leave nothing in docker ps -a or docker network ls. If all pass, I authorize one fix commit on this branch (no amend, rebase, push or PR; trailers with real decision ids, including 2026-11-10-bond-app-el-tablero-supone-una-maquina-de-un-solo-usuario). Wait for every command before ending the turn. End with a compact report: each item fixed / not fixed with file:line, checks and results, and the commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p2 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

## Informe revisión P2 ronda 1 — commit `b54dd1c` en `plan/bond-app-p2`

**H1 — CORS/tablero: FIXHEAD → FIXHO… FIXHECHO.** Bloque CORS y handler OPTIONS eliminados de `src/server/app.ts` (era un fallo: una app en 127.0.0.1:5173 leía la página y su token); `boardOrigin` fuera de `src/config.ts` y de la documentación. Tests: `tests/unit/api.test.ts:165` (ninguna cabecera `Access-Control-*` para `localhost:5173` ni `evil.example.com` en la API) y `tests/ui/board.test.ts:187-199` (mismo escrutinio en `/`, `/board.js`, `/api/v1/tickets`).

**L2 — inyección del token: HECHO.** `src/server/board.ts:46-50`: reemplazo con función (`() => tokenLiteral`), token como `JSON.stringify` con `<` → `\u003c`. Test `tests/ui/board.test.ts:219` con token conteniendo `$&` y `</script>`: sin salida del script, `$&` literal intacto.

**M3 — Attach: HECHO.** Verificado en `herdr --help` y `spike/run-spike.sh:173-197`: `herdr --remote` rechaza targets con `-` inicial y no admite opciones ssh → se usa el mecanismo P0 real: stanza `ssh_config` con `IdentityFile` del run (`IdentitiesOnly yes`), shim `ssh -F` con ruta concreta expandida al escribirla, `HOME`/`XDG_*`/`TMPDIR` aislados y `manage_ssh_config=false`; todas las rutas/valores entrecomillados con `shq()`. `web/board.ts:214-260`, funciones puras marcadas. Test `tests/ui/board.test.ts:340`: extrae del `/board.js` servido, construye con id-paths hostiles y ejecuta en bash — el `ssh -G` real confirma que el ssh ve `identityfile /ke y/id_'1'`, hostname y port del run (funciona tal cual se copia).

**M4 — rebuild: HECHO.** `src/runner/image-builder.ts`: `DOCKER_BUILDKIT=0` (`:80`), `--pull` (`:60`), versiones opcionales `bond|herdr|pi` validadas `^[A-Za-z0-9._-]+$` → `--build-arg` (`:70`), timeout 15 min (`:81`), exe `execFile` con array argv. `orchestrator.ts:843-857`: guard → `RebuildInProgressError` → **409**; `InvalidVersionError` → **400** sin tocar docker (`app.ts:414-421`); stderr de docker solo a log, fuera de la respuesta. Tests sobre la **función real** con execFile inyectable (stub de `rebuildRunnerImage` eliminado de los tests): `tests/unit/image-builder.test.ts` (argv/env/timeout/`--build-arg`, rejectiones, no-fuga de stderr) y `tests/ui/board.test.ts:458` (200 simple y con pins, 400 con `1.0; rm -rf /`, `a b`, `v$(x)`; docker no invocado; concurrencia `[200,409]`; 401 sin token).

**D18 — HECHO.** `README.md:5` y `AGENTS.md:10` documentan el supuesto de máquina de un solo usuario y qué revisar si cambia (decisión del hub `…el-tablero-supone-una-maquina-de-un-solo-usuario`, no re-registrada).

**Decisión de serving actualizada** (`docs/decisions/…forma-de-servir-el-tablero…md`): sin `boardOrigin`, con escape del token y endurecimiento del rebuild; **sigue proposed** — pendiente de tu `/accept`.

**No tocado:** M2 y el resto de lows (L7 entrecomillado sí cayó de paso en M3; `erasableSyntaxOnly` en `tsconfig.board.json` no). Sin amend/rebase/push/PR. Nota del camino: el endpoint leía el body solo con `Content-Length`; ahora usa `readJson` igual que el resto de la API (funciona con chunked).

**Checks:** `typecheck` ✅ · unit **45/45** ✅ · integration **17 pass, 2 skipped** ✅ · ui **10/10** ✅ · `docker ps -a`/`network ls` con `label=bond-app=true`: 0/0 ✅

**Commit:** `b54dd1c` `fix(P2): close review round 1 findings on board serving and rebuild` — 12 ficheros, +460/−58, trailers `Agent: pi/kevin` y `Decision:` con `…forma-de-servir-el-tablero-…` y `…el-tablero-supone-una-maquina-de-un-solo-usuario`.

Siguiente paso recomendado: tu revisión local de `b54dd1c` (ronda 2 de la revisión de P2); alternativa: parar aquí.
