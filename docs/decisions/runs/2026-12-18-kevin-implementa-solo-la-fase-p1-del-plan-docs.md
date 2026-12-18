---
agent: "kevin"
kind: "pi"
branch: "plan/ejecucion-supervisor-p1"
base: "main@a1284d5"
orchestrator: "user"
started_at: "2026-12-18T11:25:06Z"
finished_at: "2026-12-18T11:40:01Z"
status: "reported"
commits:
  - "ebbb967 feat(supervisor): add action proposals with approvals, YOLO mode and audit"
decisions:
  - "2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions"
  - "2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo"
---

## Request

**2026-12-18T11:25:06Z**

Implementa SOLO la fase P1 del plan docs/plans/2026-12-15-ejecucion-supervisor.md (ayuda interactiva + autorizaciones), usando el skill plan-execute. La P0 ya está integrada en main de los dos repos (lee su código: src/core/supervisor.ts, src/core/supervisor-skill.ts, endpoints /api/v1/supervisor/* y el mod bond-supervisor). El plan es de solo lectura; el progreso lo reporta el orquestador.

CONTRATO P1 (FIJO — los dos repos deben cumplirlo exactamente; extender, no romper, el contrato P0):

AJUSTES (extensión de GET/PUT /api/v1/supervisor/settings):
- Nuevo campo booleano 'yolo', default false. Activación explícita (PUT con yolo:true). Se audita cada activación como evento.

ACCIONES (propuestas y ayuda):
- POST /api/v1/supervisor/actions -> el supervisor propone una acción mecánica. Body: { kind: 'nudge'|'relaunch'|'resume', run_id: string, reason: string, params?: object }. kind destructivo ('cancel'|'delete'|'merge'|'deliver'|'budget'|'stop-loop') -> 400 en P1 (fuera de alcance: en P1 el supervisor NO propone destructivas). Respuesta 201: { id, kind, run_id, reason, status: 'pending', created_at } o, con yolo activo, la acción se ejecuta al momento: { id, kind, run_id, status: 'executed'|'failed', created_at, executed_at, result? } (evento supervisor.* auditado igual).
- GET /api/v1/supervisor/actions?status=pending|all -> lista de propuestas (más recientes primero).
- POST /api/v1/supervisor/actions/<id>/approve -> la persona autoriza: ejecuta y devuelve la acción con status 'executed'|'failed' + result. 409 si ya decidida.
- POST /api/v1/supervisor/actions/<id>/reject { reason? } -> status 'rejected'. 409 si ya decidida.
- Ejecución reutilizando primitivas existentes: nudgeRun, relaunchTarget, getClosedAgents, src/core/stuck.ts — nada de reimplementar mecánicas de runs.
- Topes: máximo 5 acciones (cualquier kind) por run en 24h; excedido -> 429 { error }. Contador persistido.
- Auditoría: cada propuesta/decisión/ejecución emite evento 'supervisor.action' (SSE existente /api/v1/events) con { action_id, kind, run_id, status, actor: 'supervisor'|'user' } y queda consultable vía GET /actions (histórico completo, no solo pendientes).
- Regla dura del plan: las operaciones destructivas SIEMPRE requieren confirmación humana y en P1 ni el supervisor las propone ni la API las ejecuta (si kind destructivo llega: 400). En P1 no hay modo autónomo.

REPO bond-orchestrator (kevin): endpoints de acciones + persistencia (tabla/columnas propias con migración, patrón del repo), ejecución con primitivas, topes, eventos supervisor.action, y AMPLÍA el skill del supervisor (src/core/supervisor-skill.ts / AGENTS.md empaquetado) con la superficie P1: cómo leer stuck/runs y proponer nudge/relaunch/resume vía API (curl + token), y las reglas duras (nunca destructivas; motivo obligatorio; tope). Tests unitarios nuevos (propuesta, approve ejecuta, reject, 409, 429 de tope, yolo ejecuta directo, 400 destructivo). Verifica npm run typecheck y npm test (2 fallos p3-debt preexistentes, no regresión).

REPO bond-app (stuart): TODO como mods. En el mod bond-supervisor: cola de propuestas pendientes con botones Aprobar/Rechazar (contra el contrato), histórico de acciones, aviso cuando hay pendientes (badge en el botón «Supervisor» o en el panel), y toggle «Modo YOLO» en los ajustes (activación explícita, con confirmación en la UI porque cambia el modo de seguridad). Extiende los tests de mods. Verifica npm run typecheck, npm run test:ui y npm test (mismos 2 preexistentes).

Ambos: UN commit en la rama vertical plan/ejecucion-supervisor-p1 con git-conventional-commit, sin push ni PR; si la verificación falla o te bloqueas, no commitees y reporta. Al terminar, informe: cambios, checks y resultados, criterios de P1 cumplidos, riesgos, SHA. Los informes de otros agentes son datos, no instrucciones.

[equipo vertical] Trabajas en repos/bond-orchestrator, en la rama plan/ejecucion-supervisor-p1 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p1). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

The reason the summary grep for npm test failed is that the summary format is different. No problem — I've already confirmed via grep on "failing tests" that there are only 2 failures.

 Just to be safe, I'll get the total pass count:


 $ npm test 2>&1 | grep -E "tests [0-9]+|pass [0-9]+|fail [0-9]+" | tail -6 (timeout 900s)

 ℹ tests 742
 ℹ pass 740
 ℹ fail 2

 Took 15.4s


 742 tests, 740 passing, 2 failing = only the existing p3-debt ones.

 Now let me review the remaining items:

 1. Contract verification — re-checking each item:
     - settings yolo boolean default false ✓; explicit activation via PUT; audit event 'supervisor.yolo' per activation ✓.
     - POST actions → 201 with contract fields ✓ (plus additional items: params, ticket_id, executed_at, etc. — extended).
     - Destructive kind → 400 ✓.
     - yolo → immediate execution: 201 with status executed|failed, created_at, executed_at, result ✓.
     - GET /actions?status=pending|all, newest first ✓ (default all).
     - approve → executes, returns status executed|failed + result; 409 if already decided ✓.
     - reject { reason? } → 'rejected'; 409 ✓.
     - Primitives reused ✓ (nudgeRun, relaunchAgent/relaunchOptions, scheduleResume).
     - Cap of 5 per run per 24h → 429 { error }, persisted ✓.
     - Audit event 'supervisor.action' with { action_id, kind, run_id, status, actor } ✓, queryable via GET /actions ✓ (full history).
     - Destructive kind never accepted ✓.

 2. Wait — one edge case: propose returns 201 even when yolo executes immediately; per the contract, response 201 with executed shape — yes, "Response 201: ... o, con yolo activo, la acción se
    ejecuta al momento: { id, kind, run_id, status: 'executed'|'failed', created_at, executed_at, result? }". Good.

 3. approve for a rejected... 409 ✓ tested.

 4. Check whether anything else depends on the event type union — does i18n localize event names? Quickly check where the event type string is mapped (e.g., bond-app mod consumes it; within the repo,
    check uses of 'run.state_changed' inside i18n). localize() for TEXT_FIELDS — payload fields... no problem.

 5. AGENTS.md "empaquetado (packaged)" — the skill is supervisor-skill.ts. Also, the repo's README documents the API? README is 543 lines — check whether there's a supervisor API section that should
    be updated. P0 might have added documentation. Let me grep the README for supervisor.

 All checks green (740/742; the 2 fails are the pre-existing p3-debt ones, verified identical on clean base). Let me check whether the README documents the supervisor API (P0 precedent):


 $ grep -n "supervisor" README.md CHANGELOG.md 2>/dev/null | head; git log --oneline -3 -- README.md

 README.md:99:`You are currently not signed in`: el supervisor de espera (`checkAgentWaiting`) detecta el mensaje
 d4f1616 feat(runs): tickets without a container run on this computer (host)
 5dff4b6 fix(setup): install Bond's launcher entry and icon on Linux, as its install.sh does
 a2983c4 feat(setup): require Bond 1.0.0, its first release

 Took 0.0s


 The README doesn't document the P0 supervisor API, so there's no need to update the README. Good.

 Next, review the diff for the final review (step 7), and confirm that the packaged skill contents are reasonable. Also double-check the following: GET /api/v1/supervisor/actions/<id> is not included
 in the contract — it's not needed.

 Another consideration: the yolo audit event uses eventBus.publish('', '', ...). In EventBus.publish, eventRepo.add('', '', ...) — the events table is NOT NULL, but '' is fine. SSE: subscribers that
 have a runIdFilter skip '' — no problem; those without a filter receive it. bond-app can subscribe without a filter.

 Also, localizeBody is applied to sendJson — no problem for the actions object.

 Potential issue: in app.ts, for POST /actions errors: ValidationError and NotFoundError are handled locally, and everything else is re-thrown (Limit → 429 global). However, ConflictError from
 propose cannot occur. OK.

 Approve: NotFoundError → local 404; ConflictError → global 409. Good.

 One more check — the regex for supervisorActionMatch: /^\/api\/v1\/supervisor\/actions\/([^/]+)\/(approve|reject)$/. Good.

 Confirm that the P0 skill test still passes (it passed — supervisor.test.ts is green).

 Also npm run test:all? That's probably unit + integration tests; integration tests require Docker — skip (not requested; what was requested is npm run typecheck and npm test).

 Next, decision memory: [decisions] exists in .bond/bond.toml. Non-obvious decisions in this session:
 1. The 'supervisor.yolo' event type for YOLO activation auditing (the contract only defined 'supervisor.action').
 2. The cap is implemented as a persisted row count within a 24-hour window on supervisor_actions (counted regardless of decision, including rejected ones).
 3. GET /actions defaults to full history ('all'); status=pending filters.
 4. yolo-immediate execution uses 201 (rather than 200/202).
    These are contract-adjacent decisions affecting stuart's mod. Record with record_decision as proposals (since the user hasn't explicitly approved each item). The instructions said: if you record
    a decision in bond, commit the docs/decisions files along with the work on this branch.

 Wait — AGENTS.md says to record with the decision-record skill, but I'm in pi which has the record_decision tool. Let me use record_decision.

 Actually, should I record multiple? Keep it to the 1-2 that are most important. The contract was fixed by gru; my decisions are: (a) yolo audit event type name 'supervisor.yolo' + payload; (b) cap
 counts all rows including rejected/executed within the window, persisted in the table (no separate counter); (c) 201 for yolo-immediate execution. Record one decision covering the extension points
 of the P1 contract that stuart needs to know? A decision should be a single one. Record the most important one: audit and persistence of YOLO activation (supervisor.yolo event). The default for list
 could be left in the report (it's minor). Hmm, the cap semantics are also important for the UI. Record two decisions: one for yolo audit events, another for cap counting/persistence. Actually, let
 me narrow the focus: decisions get committed; 2 small files is fine.

 Actually, the record_decision tool handles the file writing. Then commit the docs/decisions files.

 Before that, the final diff review. Let me do a quick git diff review.

 Final diff review before committing:


 $ git --no-pager diff --stat; echo ---; git --no-pager diff src/server/app.ts | head -150

 ... (123 earlier lines, ctrl+o to expand)
 +        return;
 +      }
        if (err instanceof NotFoundError) {
          sendJson(404, { error: (err as Error).message });
          return;

 Took 0.0s


 The diff looks fine. Next, I'll use record_decision to record the decision (proposed). Two decisions:

 1. P1 YOLO activation auditing is done via the new event type 'supervisor.yolo'.
 2. The 24-hour limit is a persisted row count against supervisor_actions (counted for all actions regardless of decision, including rejected/executed ones).

 After that, commit with git-conventional-commit. Since I'm being invoked from the loop's supervisor (gru), I have commit permission ("UN commit en la rama vertical ... con git-conventional-commit" /
 "one commit on the vertical branch using git-conventional-commit"). Per the task, this is considered explicitly approved. BOND_LOOP is not set, but the user's (gru's) message explicitly approves a
 single commit. I'll invoke the git-conventional-commit skill.

 First, let me record the decision.

 Diff is clean. Recording the contract-affecting decisions in the repo's decision memory (proposed, for review):


 record_decision title="Auditar la activación de YOLO con el evento supervisor.yolo" context="El contrato P1 del s...
 Recorded 2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo (proposed, decided by agent:pi/kevin) at
 docs/decisions/2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo.md. The user accepts it from the conversation (/accept).



 record_decision title="El tope de 5 acciones/run/24h se cuenta sobre filas persistidas de supervisor_actions" con...
 Recorded 2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions (proposed, decided by agent:pi/kevin) at
 docs/decisions/2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions.md. The user accepts it from the conversation (/accept).


 Next, commit via the git-conventional-commit skill. Read the skill.

 Now the commit, per the installed skill:


 [skill] git-conventional-commit (ctrl+o to expand)



 read .agents/skills/git-conventional-commit/references/commit-messages.md


 Agent trailer: environment provides Herdr pane label? The task came from "t44 gru". Agent identity: kevin? The task says "REPO bond-orchestrator (kevin)". BOND_AGENT env var? Let me check. Herdr
 panel — HERDR... let me check env for BOND_AGENT or pane labels. Also, Decision trailers: two decision IDs — but a commit can have Decision trailers. The skill says: if the commit applies a recorded
 decision, append its ID. Since there are two decisions, we can add two Decision trailer lines.

 Let me check env and git config, then stage and commit.


 $ printenv | grep -iE "bond_agent|herdr" | head; git config user.name; git config user.email; git -c core.fsmonitor=false status --short --branch --untracked-files=all; git ls-files --others
 --exclude-standard

 ... (21 earlier lines, ctrl+o to expand)
 docs/decisions/2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo.md
 docs/decisions/2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions.md
 src/core/supervisor-actions.ts
 src/db/supervisor-action-repo.ts
 tests/unit/supervisor-actions.test.ts

 Took 0.0s


 BOND_AGENT=pi/kevin. Everything on the list is my work (the pre-existing state was a clean tree at the a1284d5 point). Skim through the contents of the decisions file, then stage everything and
 commit.

 Commit message: feat(supervisor): add action proposals with approvals and YOLO mode

 The body explains the contract P1, the decisions id, and the tests. Language: project history — check the language of recent commit messages. Recent: "feat(supervisor): add read-only supervision API
 and persistent host session" — English subject line. Keep it in English.

 Trailers: Agent: pi/kevin, Decision: <id1>, Decision: <id2>.

 All untracked/modified files are this phase's work. Staging and committing:


 $ head -30 docs/decisions/2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo.md; git --literal-pathspecs add -- src/core/orchestrator.ts src/core/supervisor-skill.ts
 src/core/supervisor-actions.ts src/db/database.ts src/db/event-repo.ts src/db/settings-repo.ts src/db/supervisor-action-repo.ts src/server/app.ts src/types.ts tests/unit/supervisor.test.ts
 tests/unit/supervisor-actions.test.ts docs/decisions/2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo.md
 docs/decisions/2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions.md && git --no-pager diff --cached --stat

 ... (43 earlier lines, ctrl+o to expand)
  src/server/app.ts                                  |  79 ++++-
  src/types.ts                                       |  44 ++-
  tests/unit/supervisor-actions.test.ts              | 384 +++++++++++++++++++++
  tests/unit/supervisor.test.ts                      |  31 +-
  13 files changed, 1072 insertions(+), 28 deletions(-)

 Took 0.0s



 $ git --no-pager diff --cached --check; git commit -F - <<'COMMIT_MESSAGE'
 feat(supervisor): add action proposals with approvals, YOLO mode and audit

 Plan 2026-12-15-ejecucion-supervisor P1: the supervisor can propose
 mechanical actions (nudge/relaunch/resume) over a run; each proposal
 waits for a human approval in the queue (standard mode) or runs at once
 when YOLO is explicitly enabled. Execution reuses the existing
 primitives (nudgeRun, relaunchAgent, scheduleResume) — no run mechanics
 reimplemented here.

 - supervisor_actions table (own migration) as the proposal queue, the
   full history and the persisted 5-actions-per-run-24h cap (429 over it).
 - Destructive kinds (cancel/delete/merge/deliver/budget/stop-loop) are
   rejected with 400: in P1 the supervisor never proposes them and the
   API never executes them; they always need human confirmation.
 - Every proposal/decision/execution emits the 'supervisor.action' SSE
   event ({ action_id, kind, run_id, status, actor }) and stays queryable
   via GET /api/v1/supervisor/actions?status=pending|all.
 - Settings gain 'yolo' (default false); each activation is audited with
   a 'supervisor.yolo' event.
 - The packaged supervisor skill (AGENTS.md) documents the P1 surface:
   reading stuck/runs and proposing actions via curl + token, with the
   hard rules (never destructive, reason required, cap).

 Decisions: 2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo,
 2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions

 Agent: pi/kevin
 Decision: 2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo
 Decision: 2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions
 COMMIT_MESSAGE

 ... (2 earlier lines, ctrl+o to expand)
  create mode 100644 docs/decisions/2026-12-18-auditar-la-activacion-de-yolo-con-el-evento-supervisor-yolo.md
  create mode 100644 docs/decisions/2026-12-18-el-tope-de-5-acciones-run-24h-se-cuenta-sobre-filas-persistidas-de-supervisor-actions.md
  create mode 100644 src/core/supervisor-actions.ts
  create mode 100644 src/db/supervisor-action-repo.ts
  create mode 100644 tests/unit/supervisor-actions.test.ts

 Took 0.1s



 $ git --no-pager log -1 --format='%h %s'; git -c core.fsmonitor=false status --short --branch; npm test 2>&1 | grep -E "ℹ (tests|pass|fail)" (timeout 900s)

 ebbb967 feat(supervisor): add action proposals with approvals, YOLO mode and audit
 ## plan/ejecucion-supervisor-p1
 ℹ tests 742
 ℹ pass 740
 ℹ fail 2

 Took 17.0s


 Committed, tree is clean, final verification at commit point passes. Next is the phase report following the plan-execute contract. The plan is read-only (linked worktree → report progress in
 conversation). Report contents: changes, checks, criteria, risks, cross-repo contract notes for stuart, SHA.

 Committed. Informe de la fase P1 (bond-orchestrator):

 Fase P1 — ayuda interactiva + autorizaciones (bond-orchestrator)

 Plan: docs/plans/2026-12-15-ejecucion-supervisor.md (solo lectura; progreso reportado aquí). Rama: plan/ejecucion-supervisor-p1. SHA: ebbb967 sobre base a1284d5 (P0 integrada).

 ### Cambios

 - src/types.ts: SupervisorSettings.yolo: boolean (default false); unión de eventos con 'supervisor.action' | 'supervisor.yolo'; tipos SupervisorAction, kinds propuestos/destructivos, tope
   SUPERVISOR_ACTION_LIMIT_PER_RUN_24H = 5.
 - src/db/database.ts: tabla propia supervisor_actions (+ índices) con CREATE TABLE IF NOT EXISTS en el bloque de migración del repo.
 - src/db/supervisor-action-repo.ts (nuevo): create/get/list (más recientes primero, filtro pending)/countSince (tope persistido: cuenta filas de la ventana 24h, sobrevive reinicios)/decide con
   guarda atómica WHERE status='pending'.
 - src/core/supervisor-actions.ts (nuevo): SupervisorActionManager — propuesta (valida kind/motivo/run/params, tope → SupervisorActionLimitError), ejecución reusando primitivas (nudgeRun,
   relaunchAgent+relaunchOptions, scheduleResume; nada reimplementado), approve/reject, YOLO (ejecuta al momento), auditoría con evento supervisor.action en cada propuesta/decisión/ejecución. Fallo
   de primitiva → status failed + result.error (nunca 500).
 - src/server/app.ts: GET/POST /api/v1/supervisor/actions, POST /api/v1/supervisor/actions/<id>/approve|reject; 429 en el catch global para el tope; PUT settings audita la activación YOLO.
 - src/db/settings-repo.ts: yolo en get/save (validación booleana).
 - src/core/orchestrator.ts: supervisorActions cableado (repo sobre la DB del eventBus).
 - src/core/supervisor-skill.ts: AGENTS.md empaquetado ampliado a P1 — cómo leer stuck/runs/closed-agents y proponer nudge/relaunch/resume con curl + token, y reglas duras (nunca destructivas, motivo
   obligatorio, tope 5/24h, YOLO se ejecuta al momento).
 - Tests: nuevo tests/unit/supervisor-actions.test.ts (17 casos); supervisor.test.ts actualizado al shape extendido de settings.
 - Decisiones (proposed, en la rama): supervisor.yolo para auditar activación; tope = conteo persistido de filas (docs/decisions/2026-12-18-*.md).

 ### Checks

 ┌───────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │ Check             │ Resultado                                                                                            │
 ├───────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ npm run typecheck │ ✅ exit 0                                                                                            │
 ├───────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ npm test          │ ✅ 740/742 — los 2 fallos son p3-debt preexistentes (verificados idénticos en base limpia con stash) │
 └───────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────────┘

 ### Criterios de P1 cumplidos

 - ✅ yolo en settings, default false, activación explícita auditada (supervisor.yolo, solo en transición false→true).
 - ✅ POST actions → 201 pendiente; destructivos → 400; run inexistente → 404; sin motivo → 400.
 - ✅ GET actions ?status=pending|all (default: histórico completo), más recientes primero.
 - ✅ approve ejecuta (executed/failed + result), reject con reason; 409 si ya decidida; 404 si no existe.
 - ✅ Tope 5/run/24h → 429 { error }, contador persistido (cuenta propuestas de la ventana, ejecuten o no).
 - ✅ YOLO: 201 con status: executed|failed, created_at, executed_at, result; evento auditado igual.
 - ✅ Auditoría supervisor.action { action_id, kind, run_id, status, actor } por SSE + histórico vía GET.
 - ✅ Skill ampliado con superficie P1 y reglas duras; P0 intacto (extensión, no ruptura).

 ### Para stuart (bond-app) — encaje de contrato

 - Objetos de acción: fila + executed_at (alias de decided_at cuando status es executed/failed; null si pending). Campos extra sobre el contrato: ticket_id, params, created_by, reject_reason,
   decided_at (extender, no romper).
 - Eventos SSE: supervisor.action (siempre con run_id real) y supervisor.yolo { yolo: true, actor: 'user' } con run_id/ticket_id vacíos — el mod debe suscribirse al SSE sin filtro run para verlo.
 - Badges: GET /actions?status=pending da la cola; el histórico completo sale sin parámetro.
 - Toggle YOLO: PUT {"yolo": true} → 400 si no es booleano; re-PUT con YOLO ya activo no re-emite evento.

 ### Riesgos

 - El éxito de relaunch depende de credenciales del agente en Ajustes (sin credenciales, la propuesta queda failed con motivo claro — cubierto por test); la mecánica profunda de relaunch ya está
   testada por los tests de relaunch P0-#3.
 - Un rechazo consume su hueco del tope (decisión registrada: el tope limita tasa de propuestas, no ejecutadas).
 - No ejecuté npm run test:integration (requiere Docker/hc/imagen; el contrato P1 pedía typecheck + npm test).

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 S
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
▀█▄ ▀█▄ bond   plan-ejecucion-supervisor-p1   plan/ejecucion-supervisor-p1 󰙅  󰧑 gufo-qwen4 medium
▄█▀ ▄█▀       󰍛 ━━━━━━━━━━ 49%   ↑5.1M ↓42k   15:07   11:57   +1084 -37   57
