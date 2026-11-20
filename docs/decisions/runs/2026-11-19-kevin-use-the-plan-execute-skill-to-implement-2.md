---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-wizard-configuracion-p1"
base: "main@40bc3bf"
orchestrator: "pi"
started_at: "2026-11-19T10:07:11Z"
finished_at: "2026-11-19T10:17:45Z"
status: "reported"
commits:
  - "40281a9 feat(api): estado de configuración del orquestador para el wizard"
decisions:
  - "2026-11-19-sonda-de-la-imagen-runner-para-el-estado-de-configuracion"
  - "2026-11-19-contrato-del-agregado-get-put-api-v1-setup-w-p1"
---

## Request

**2026-11-19T10:07:11Z**

Use the plan-execute skill to implement only W-P1 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-19-bond-app-wizard-configuracion.md (bond-app revision 40bc3bf). This is a linked worktree: treat the plan file as read-only and report progress in your answer. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-wizard-configuracion-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

Working tree limpio tras el commit. Reporte final de la fase:

## Informe W-P1 — Estado de configuración en el orquestador

**Fuente y alcance.** Plan `2026-11-19-bond-app-wizard-configuracion`, fase **W-P1**, revisada sobre bond-app `main` @ `40bc3bf` (HEAD de partida de la rama). Repo: **bond-app**, rama `plan/bond-app-wizard-configuracion-p1` (worktree vinculado → el fichero de plan se ha tratado como **solo lectura**; el progreso va aquí). Sin cambios preexistentes ni en el índice al empezar. El plan de imagen (`ARG AGENTS`) no toca esta fase: no fue necesaria la degradación del paso 4.

**Cambios** (todos en bond-app):
- `src/types.ts` — `SETUP_AGENTS` (pi, claude, codex, copilot, agy — D-W3) + `isSetupAgent`, tipos `RunnerImageInfo` y `SetupState`.
- `src/db/database.ts` — tabla clave/valor `app_settings` (`CREATE TABLE IF NOT EXISTS`, sin migraciones).
- `src/db/settings-repo.ts` — `getSetting/setSetting` + `getSetupSelection/saveSetupSelection` (`setup_done` solo por escritura explícita; JSON corrupto lee selección vacía).
- `src/core/setup.ts` *(nuevo)* — `buildSetupState` (cálculo puro de `complete`) y `parseRunnerManifest` (manifiesto `/opt/runner-agents`).
- `src/runner/docker-client.ts` — `inspectRunnerImage`: `docker image inspect` + lectura del manifiesto con `docker run --rm --network none --entrypoint cat`; docker ausente/que falla → imagen ausente; imagen vieja sin manifiesto → `present` sin `agents`.
- `src/core/orchestrator.ts` — `getSetupState()` (recalcula en cada llamada) y `saveSetup()`.
- `src/server/app.ts` — `GET/PUT /api/v1/setup` (deny-by-default ya cubre auth); PUT valida `agents_selected` (desconocido → 400, deduplica) y `setup_done` booleano.
- `tests/unit/setup-api.test.ts` *(nuevo)* — 14 tests; `README.md` — sección «Estado de configuración (W-P1)».
- `docs/decisions/` — dos decisiones **proposed** (mías, pendientes de tu aceptación con `/accept`): `2026-11-19-contrato-del-agregado-get-put-api-v1-setup-w-p1` y `2026-11-19-sonda-de-la-imagen-runner-para-el-estado-de-configuracion`.

**Criterios de aceptación y evidencia** (todo sobre el árbol de trabajo commiteado en `40281a9`):

| Criterio | Resultado | Evidencia |
| --- | --- | --- |
| 1. DB vacía → `complete:false`, `setup_done:false`, agentes `configured:false` | verificado | test «empty database…» + curl real: respuesta con los 5 agentes en false |
| 2. Credencial de agente / sesión de gh reflejadas sin reiniciar | verificado | test «the aggregate reflects credentials… without a restart» + curl con PUT válido |
| 3. PUT valida `agents_selected` (desconocido → 400) y persiste; `setup_done` solo vía PUT explícito | verificado | tests de validación (incl. `opencode`→400, tipos, no persistencia en rechazos) + curl: `["opencode"]`→400, `["pi","agy"]` persistido |
| 4. Tests de los dos endpoints y de `complete` (huecos gh / cero agentes / imagen ausente) | verificado | `buildSetupState: each gap makes complete false` + suite de endpoints |
| Verification del plan: `npm run typecheck && npm test` + curl | verificado | typecheck limpio; `npm test` **239/239** (incluidos los 14 nuevos); curl contra orquestador con `--data-dir` temporal en loopback, sin secretos en log |

**Progreso del plan** (para la tabla, no escrita por ser plan ajeno al worktree): W-P1 → `implemented` + `passed` (verificación), Review `pending`; acciones 1 y 2 marcables; la 3 (evidencia presentada) queda a la espera de tu revisión. Siguiente paso recomendado: **revisar/aceptar W-P1 antes de ejecutar W-P2** (depende de estos endpoints).

**Riesgos / pendientes.**
- `GET /setup` sondea docker en cada llamada (sin caché): ~100–500 ms si docker está; decisión registrada como proposed por si prefieres TTL en W-P2.
- La imagen local `bond-app-runner:p5` no tiene aún manifiesto (es anterior a la P1 del plan de imagen): el probe real devolvió `present:true` sin `agents`, comportamiento esperado y probado.
- Dos decisiones `proposed` esperan tu aceptación; `bond decisions check` marca solo colgantes preexistentes de commits antiguos, nada de esta fase.
- `test:ui`/`test:integration` no corren en W-P1 (no toca mods ni requiere hc); la verificación del plan no las pedía.

**Commit:** `40281a9` — `feat(api): estado de configuración del orquestador para el wizard` (11 ficheros, +592/−1, con trailers `Agent:`/`Decision:`). Sin push, sin PR, W-P2 sin empezar.

Siguiente paso recomendado: revisar la evidencia y aceptar (o pedir cambios de) las dos decisiones proposed; respuesta corta: «acepto las dos decisiones» o «cambios en W-P1: …».
