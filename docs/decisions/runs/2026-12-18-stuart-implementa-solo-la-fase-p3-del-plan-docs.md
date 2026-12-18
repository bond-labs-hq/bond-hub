---
agent: "stuart"
kind: "pi"
branch: "plan/ejecucion-supervisor-p3"
base: "main@aeb9196"
orchestrator: "user"
started_at: "2026-12-18T12:56:22Z"
finished_at: "2026-12-18T13:10:54Z"
status: "reported"
commits:
  - "2e8ec86 feat(app): sección Factoría, destructivas en la cola y badge «?» (P3)"
decisions:
  - "2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion"
  - "2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna"
  - "2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio"
---

## Request

**2026-12-18T12:56:22Z**

Implementa SOLO la fase P3 del plan docs/plans/2026-12-15-ejecucion-supervisor.md (paridad con la UI + pulido). P0-P2 están integradas en main (lee src/core/supervisor*.ts y el mod bond-supervisor). Plan de solo lectura. DECISIÓN DEL ORQUESTADOR: el servidor MCP / CLI 'bond supervisor' queda FUERA de esta fase (el plan lo condiciona a «si la ergonomía lo pide»; sin datos de uso que lo pidan) — no lo implementes.

CONTRATO P3 (FIJO — extender, no romper):

INFORMES COMO ARTEFACTO (bond-orchestrator):
- POST /api/v1/supervisor/reports { title: string (<=200), body: string markdown (<=200KB), scope?: string } -> 201 { id, title, scope, created_at }; persiste en <dataDir>/supervisor/reports/ (fichero .md + índice en settings/db como el resto); evento supervisor.report.
- GET /api/v1/supervisor/reports -> lista { id, title, scope, created_at } más recientes primero (máx 50).
- GET /api/v1/supervisor/reports/<id> -> { id, title, scope, created_at, body }.
- 400 title/body vacíos o fuera de tamaño; 404 id inexistente. El skill del supervisor se amplía: puede y debe guardar sus informes-resumen como artefactos (además del chat).

DESTRUCTIVAS CON CONFIRMACIÓN (bond-orchestrator + bond-app):
- POST /api/v1/supervisor/actions acepta ahora los kinds destructivos ('cancel','delete','merge','deliver','budget','stop-loop') SOLO como propuesta: status 'pending', NUNCA se ejecuta sola (ni con YOLO, ni en vigilia). Un kind destructivo sin primitiva determinista en el orquestador -> 400 claro al proponer (no se encola). Implementa la ejecución al aprobar SOLO para los kinds cuya primitiva ya exista (p. ej. cancel de run; descubre el resto leyendo el orquestador; si dudas, 400). Al aprobar una destructiva: 409 si ya decidida igual que P1; la aprobación ES la confirmación humana explícita; auditoría supervisor.action con actor 'user'.
- En vigilia (/vigilia/actions) los destructivos siguen 400 (se señalan en el digest, regla dura intacta).
- bond-app: la cola de propuestas ya las muestra; añade el marcado visual de destructivas (etiqueta visible, p. ej. «destructiva — requiere tu confirmación») en propuesta pendiente y en histórico. Nunca ofrezcas botón de «aprobar» que no pase por la cola.

PANEL DEL SUPERVISOR (bond-app):
- Sección «Factoría» en el panel bond-supervisor: usa GET /api/v1/supervisor/status (runs en marcha con supervisable, tickets activos, stuck) + último digest de vigilia + lista de informes (GET /reports) con visor del body. Solo lectura; las acciones siguen por la cola.

PULIDO (los dos repos, hallazgos de revisiones P0-P2):
- bond-app: badge de pendientes — con fallo de red, ocultar el badge o marcarlo «?» (no mostrar N rancio) (hallazgo P1 nº2).
- bond-orchestrator: typo «si las proposals» en el skill empaquetado (~supervisor-skill.ts:104); test de persistencia del tope 5/24h tras re-instanciar el repo (hallazgo P1 nº3); con YOLO una propuesta emitía dos eventos supervisor.action (pending→executed) — deduplica o documenta en el contrato del evento (hallazgo P1 nº4).

Verifica al final (orchestrator: npm run typecheck + npm test; app: npm run typecheck + npm run test:ui + npm test; 2 fallos p3-debt preexistentes en ambos, no regresión). UN commit por repo en plan/ejecucion-supervisor-p3 (git-conventional-commit, sin push ni PR). Informe final: cambios, checks y resultados, criterios de P3 cumplidos, riesgos, SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/ejecucion-supervisor-p3 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond-orchestrator (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-ejecucion-supervisor-p3). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

$ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && git stash -u >/dev/null && npm test 2>&1 | grep -E "^ℹ (tests|pass|fail)|✖ hub|✖ M-4" | head; git
 stash pop >/dev/null && git status --short (timeout 600s)

 ... (6 earlier lines, ctrl+o to expand)
 ✖ M-4: analysisArgv passes model only when ticket.agent is pi (6.43694ms)
  M app/mods/bond-supervisor/main.js
  M app/mods/bond-supervisor/model.js
  M app/mods/bond-titlebar/main.js
  M tests/ui/mods.test.ts

 Took 11.5s


 Confirmed: the same 2 failures exist on a clean tree too — these are pre-existing p3-debt ones, not regressions.

 Wait — but test:ui passed with 177 tests. The task says "2 fallos p3-debt preexistentes en ambos (2 pre-existing p3-debt failures in both)" (both orchestrator and app). Here they show up in npm test
 (unit). OK.

 Now: should I also verify the rendering of the panel snapshot? Already done with test:ui.

 Next: are there other points in P3 that fall under bond-app?

 Reviewing the contract:
 1. INFORMES COMO ARTEFACTO (bond-orchestrator) — Kevin. My side: the report list/viewer in the panel ✔; skill expansion is on the orchestrator side.
 2. DESTRUCTIVAS (bond-orchestrator + bond-app): my side — visual marking in pending and history ✔; no approve button outside the queue ✔ (only inside the queue).
 3. PANEL DEL SUPERVISOR «Factoría» ✔ (status + digest summary + report with viewer, read-only).
 4. PULIDO bond-app: badge ✔. (Other polish items are in orchestrator: Kevin.)

 Wait — there's one more detail in the destructive ops contract: "bond-app: la cola de propuestas ya las muestra; añade el marcado visual de destructivas ... Nunca ofrezcas botón de «aprobar» que no
 pase por la cola. (bond-app: the proposals queue already shows them; add visual marking for destructive ops ... Never offer an 'approve' button that doesn't go through the queue.)" Done.

 Should I also consider the bond-settings mod — does it show supervisor actions? No.

 Next, decision memory: repo has [decisions]. Are there any non-trivial decisions here? Candidates:
 - "Badge de pendientes con fallo de red: se marca «?» en vez de conservar el último número o de ocultarse (Pending badge on network failure: marked with «?» rather than keeping the last number or
   being hidden)" — a settled design choice. P1 finding #2. Worth recording? It's small. Probably.
 - "El resumen del digest de vigilia en la sección Factoría es un puntero (el digest completo sigue en «Vigilia nocturna») (The night watch digest summary in the Factoría section is a pointer (the
   full digest stays in «Vigilia nocturna»))" — a design decision to avoid duplicating the digest.
 - More importantly: contract alignment with bond-orchestrator (UI treats destructive kinds only via isDestructiveActionKind; the approval in the queue is the human confirmation). But the
   orchestrator-side decision is Kevin's.

 Per AGENTS.md, record non-trivial decisions via record_decision (proposed unless user-confirmed). The task instructions don't explicitly ask me to record, but "Si registras decisiones con bond,
 commitea los ficheros de docs/decisions/ en esta rama (If you record decisions with bond, commit the docs/decisions/ files on this branch)". Recording 1–2 decisions seems appropriate. Let me record:

 1. "En bond-app las destructivas del supervisor se marcan en la cola y su aprobación es la confirmación; el badge de pendientes pasa a «?» con fallo de red (In bond-app, the supervisor's destructive
    ops are marked in the queue and their approval is the confirmation; the pending badge switches to «?» on network failure)" — hmm, should I split into two?

 Decision A: P3 UI: destructive proposals marked in the queue (pending + history); approval in the queue is the explicit human confirmation; the UI never offers approval outside the queue, nor does
 it handle destructive kinds literally (everything via isDestructiveActionKind).

 Decision B: Pending badge with unknown state: when GET /supervisor/actions fails, bond-supervisor sets shared to "?" and bond-titlebar shows «?» instead of a stale N (P1 finding #2: hide or mark — I
 chose to mark).

 Decision C (maybe): Factoría section is read-only; night watch digest appears as a summary pointer inside Factoría, full digest stays in the Vigilia section (no duplication).

 Record A and B; C is minor. Actually C involves a contract interpretation the orchestrator will review — recording it makes it visible. Record A, B, C briefly? Let's keep it to two: A (destructive
 UX + queue as sole path) and B (badge unknown). Fold C into A? No. Let's record A, B, C — small but real. Hmm, "no uses it for trivial details". A is real. B is medium. C is a contract-alignment
 interpretation — worth it since Kevin/reviewers need it. Record all three in one call each... record_decision is one call per decision. OK, three calls. Actually let me be selective: A and C are
 contract-related; B is the polish fix specified in the task itself ("ocultar el badge o marcarlo «?»") — that's a choice between two offered options → somewhat non-trivial. Record B too.

 Let me check bond.toml's decisions directory: docs/decisions. Use the record_decision tool.

 Then commit. The task explicitly authorizes one commit on the plan/ejecucion-supervisor-p3 branch in bond-app. Follow the git-conventional-commit skill: I read it. Message rules reference —
 .agents/skills/git-conventional-commit/references/commit-messages.md. Let me read that.

 Trailers too: bond AGENTS.md says "registra las decisiones no triviales con el skill decision-record y pon los trailers Agent: y Decision: en los commits (record non-trivial decisions with the
 decision-record skill and put the Agent: and Decision: trailers on the commits)". But the git-conventional-commit skill says "Do not add bond trailers..." — hmm, contradiction: skill says don't add
 bond trailers, project AGENTS.md says put Agent: and Decision: trailers on commits. Do project instructions (higher priority) win over the skill's default? The skill says "Follow higher-priority
 instructions, consumer project rules". The project's AGENTS.md explicitly requires trailers. So include:
 Agent: pi (me)
 Decision: <id or title>

 Let me check the decision-record skill to see the trailer format.

 Pre-existing failures confirmed (same on a clean tree). Now let me read the decision-record skill and commit-message rules before committing:


 [skill] decision-record (ctrl+o to expand)



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && cat .agents/skills/git-conventional-commit/references/commit-messages.md 2>/dev/null | head -60; git
 log -3 --format='%B' | head -30

 ... (78 earlier lines, ctrl+o to expand)
 La nota afirmaba que, sin YOLO, las propuestas de la vigilia llegaban a
 la cola; en realidad las acciones de vigilia se ejecutan al momento
 (actDuringVigil) y YOLO no las afecta. Sustituir por el comportamiento
 real: la vigilia ejecuta lo mecánico dentro de sus topes y señaliza el
 resto para la mañana. No hay tests que fijaran el texto anterior.

 Took 0.0s


 Next, record the decisions. Let's decide what's truly non-trivial:

 1. The queue as the sole passageway for destructive kinds; the queue's approval itself is human confirmation — settles a contract-level UX for P3 (the orchestrator accepts destructive operations as
    proposals only; bond-app marks them; no approval passageway outside the queue). The task's contract fixes this — this is an agreed design (the orchestrator explicitly specified it). Therefore the
    user (orchestrator/hc message) has approved it — this message is a task assignment. Can I quote the task message as confirmed_by? The task is the user's instructions: "bond-app: la cola de
    propuestas ya las muestra; añade el marcado visual de destructivas (etiqueta visible...) ... Nunca ofrezcas botón de «aprobar» que no pase por la cola." That's an explicit contract from the
    requester. Record it as accepted with confirmed_by quoting that wording.

 2. Badge "?" vs hidden — the task says "ocultar el badge o marcarlo «?»" — I chose to mark with "?". My own choice between the presented alternatives → proposed.

 3. The Factoría digest summary as a pointer — my design choice to avoid duplicating the complete digest → proposed. Hmm, is this "settling a design alternative with substantive cost"? Moderate. I'll
    record this too — because reviewers check contract items. Actually, the skill warns against noise. Record 1 (contract, accepted) and 2 (my choice, proposed). For 3, mention it in the report. Hmm
    — but 3 is exactly the sort of thing the reviewer will question ("¿dónde está el digest en Factoría?"). A recorded decision makes it reviewable. Include it as proposed. Three calls total.

 Actually wait — decision 1: is it "settled" beyond the task text? The task text itself is the contract. Recording it duplicates the plan. The skill says record when "the contract ... is settled".
 The destructive confirmation flow on the bond-app side is settled by the orchestrator's instructions. Record as accepted with a quote.

 Now, record via record_decision. Language: Spanish (project language).

 All checks pass. Now record the decisions in the repo's decision memory:


 record_decision title="Las destructivas del supervisor en bond-app se marcan en la cola y su aprobación es la con...
 Recorded 2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion (accepted, decided by agent:pi/stuart) at
 docs/decisions/2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion.md.



 record_decision title="El badge de pendientes del supervisor pasa a «?» con fallo de red (no se conserva un N ran...
 Recorded 2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio (proposed, decided by agent:pi/stuart) at
 docs/decisions/2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio.md. The user accepts it from the conversation (/accept).



 record_decision title="La sección Factoría del panel resume el último digest con un puntero; el digest completo s...
 Recorded 2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna (proposed, decided by agent:pi/stuart) at
 docs/decisions/2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna.md. The user accepts it from the conversation (/accept).


 Note: decision 2's filename is "pasa-a-con-fallo" — is "?" being stripped from the slug? Oh well, bond computed it.

 Next, following the git-conventional-commit skill, commit: check status, stage the 4 changed files + the 3 decision files, review the diff, and commit with trailer.

 The task states: "UN commit por repo en plan/ejecucion-supervisor-p3 (git-conventional-commit, sin push ni PR)" — explicit commit approval. Trailers: Agent: pi, Decision: <ids>. There are 3
 decisions; Decision trailer per commit — put them on separate lines.

 Message: since this is a feature: "feat(app): factoría read-only panel, destructive queue marks and honest pending badge (P3)" — must be under 72 characters. Something like:

 feat(app): panel Factoría, destructivas marcadas y badge «?» (P3 supervisor)

 Let me draft it:

 ```
   feat(app): sección Factoría, destructivas en la cola y badge «?» (P3)

   P3 del plan 2026-12-15-ejecucion-supervisor (lado bond-app):

   - Sección «Factoría» (solo lectura) en el panel del supervisor: runs en
     marcha con su flag supervisable, tickets activos y runs atascados de
     GET /supervisor/status, resumen del último digest de vigilia y los
     informes como artefacto (GET /supervisor/reports) con visor del body
     (GET /supervisor/reports/<id>).
   - Las destructivas llegan a la cola como propuestas 'pending': se marcan
     («destructiva — requiere tu confirmación», borde rojo) en la pendiente
     y en el histórico; su aprobación en la cola es la confirmación humana
     (ni YOLO ni la vigilia las ejecutan solas).
   - Hallazgo P1 nº2: con fallo de red el badge de pendientes pasa a «?»
     en vez de conservar un número rancio.

   Agent: pi
   Decision: 2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion
   Decision: 2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio
   Decision: 2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna
 ```

 First, check git status, and do a quick scan of the full diff to see if there's anything unintended. Then, stage explicitly.

 Decisions recorded. Now the commit — first review the full diff scope:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && git -c core.fsmonitor=false status --short --untracked-files=all && git --no-pager diff --stat

 ... (7 earlier lines, ctrl+o to expand)
  app/mods/bond-supervisor/main.js  | 215 +++++++++++++++++++++++++++++++++++---
  app/mods/bond-supervisor/model.js |  68 ++++++++++--
  app/mods/bond-titlebar/main.js    |  18 ++--
  tests/ui/mods.test.ts             |  88 +++++++++++++++-
  4 files changed, 361 insertions(+), 28 deletions(-)

 Took 0.0s



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && git --no-pager diff app/mods/bond-titlebar/main.js app/mods/bond-supervisor/model.js | head -120

 ... (115 earlier lines, ctrl+o to expand)
 index 73364ab..dfec9e1 100644
 --- a/app/mods/bond-titlebar/main.js
 +++ b/app/mods/bond-titlebar/main.js
 @@ -266,23 +266,27 @@ export default class BondTitlebar extends View {
    /** El botón «Supervisor»: abre el panel del supervisor (bond-supervisor) pidiéndole que

 Took 0.0s


 The diff looks fine. I'll stage the 4 files and 3 decision files, and commit them.

 The diff is clean. Staging and committing:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && git --literal-pathspecs add -- app/mods/bond-supervisor/main.js app/mods/bond-supervisor/model.js
 app/mods/bond-titlebar/main.js tests/ui/mods.test.ts docs/decisions/2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio.md
 docs/decisions/2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna.md
 docs/decisions/2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion.md && git --no-pager diff --cached --check && git --no-pager diff
 --cached --stat

 ... (3 earlier lines, ctrl+o to expand)
  ...-con-fallo-de-red-no-se-conserva-un-n-rancio.md |  28 +++
  ...el-digest-completo-sigue-en-vigilia-nocturna.md |  28 +++
  ...n-la-cola-y-su-aprobacion-es-la-confirmacion.md |  28 +++
  tests/ui/mods.test.ts                              |  88 ++++++++-
  7 files changed, 445 insertions(+), 28 deletions(-)

 Took 0.0s



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-ejecucion-supervisor-p3 && git commit -F - <<'COMMIT_MESSAGE'
 feat(app): sección Factoría, destructivas en la cola y badge «?» (P3)

 P3 del plan 2026-12-15-ejecucion-supervisor (lado bond-app):

 - Sección «Factoría» (solo lectura) en el panel del supervisor: runs en
   marcha con su flag supervisable, tickets activos y runs atascados de
   GET /supervisor/status, resumen del último digest de vigilia y los
   informes como artefacto (GET /supervisor/reports) con visor del body
   (GET /supervisor/reports/<id>).
 - Las destructivas llegan a la cola como propuestas 'pending': se marcan
   («destructiva — requiere tu confirmación», borde rojo) en la propuesta
   pendiente y en el histórico; su aprobación en la cola es la confirmación
   humana (ni YOLO ni la vigilia las ejecutan solas). Con YOLO activo se
   dice que las destructivas esperan aprobación.
 - Hallazgo P1 nº2: con fallo de red el badge de pendientes de la barra
   pasa a «?» en vez de conservar un número rancio.

 Agent: pi
 Decision: 2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion
 Decision: 2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio
 Decision: 2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna
 COMMIT_MESSAGE
 git --no-pager log -1 --format='%H %s' && git status --short

 ... (1 earlier lines, ctrl+o to expand)
  7 files changed, 445 insertions(+), 28 deletions(-)
  create mode 100644 docs/decisions/2026-12-18-el-badge-de-pendientes-del-supervisor-pasa-a-con-fallo-de-red-no-se-conserva-un-n-rancio.md
  create mode 100644 docs/decisions/2026-12-18-la-seccion-factoria-del-panel-resume-el-ultimo-digest-con-un-puntero-el-digest-completo-sigue-en-vigilia-nocturna.md
  create mode 100644 docs/decisions/2026-12-18-las-destructivas-del-supervisor-en-bond-app-se-marcan-en-la-cola-y-su-aprobacion-es-la-confirmacion.md
 2e8ec8636b0704ad04abb5907050c318e7842f5d feat(app): sección Factoría, destructivas en la cola y badge «?» (P3)

 Took 0.0s


 Committed as 2e8ec86. Working tree is clean.

 Final verification has already been executed: typecheck ✔, test:ui 177/177 ✔, npm test 661/663 (the 2 existing p3-debt failures are identical even on a clean tree). Should I re-run typecheck after
 the last fix? typecheck was run before test:ui passed — did the last edit (the raw: unknown[] fix) come after that? Order: typecheck failed on the splice type → fixed → ran npm run typecheck (tail
 shows only notices, passes) and test:ui passed 177/177. Then npm test + typecheck again (passed). So after the final edit: typecheck ✔.

 Wait, the last combined command npm test ... && npm run typecheck — typecheck was run and showed notices with no errors. Good.

 Now writing the final report to the orchestrator (hc context). Content to include: changes, checks + results, P3 criteria fulfilled, risks, SHA, cross-repo contract notes for Kevin.

 Done. Final report:

 Informe fase P3 — bond-app (lado UI)

 Commit: 2e8ec86 en plan/ejecucion-supervisor-p3 (repos/bond-app, sin push). Trailers Agent: y 3× Decision: en el mensaje.

 ### Cambios

 - app/mods/bond-supervisor/main.js
     - Sección «Factoría» (solo lectura, ids sup-factoria*): runs en marcha con su flag supervisable, tickets activos y runs atascados de GET /supervisor/status; resumen del último digest de vigilia
       («N líneas, M señalizadas — se lee en «Vigilia nocturna»»); lista de informes (GET /supervisor/reports) con visor del body (GET /supervisor/reports/<id> al pulsar fila, botón cerrar). Ninguna
       acción sale de la sección.
     - Destructivas marcadas: en la propuesta pendiente (borde rojo + ⚠ destructiva — requiere tu confirmación, id sup-destructive-tag-*) y en el histórico (sup-history-destructive-*). Nota额外 con
       YOLO activo: las destructivas esperan aprobación. La única vía de ejecución sigue siendo aprobar en la cola (no se añadió ningún botón fuera de ella).
     - Badge: en el catch de refreshActions, setShared(PENDING_KEY, "?") — nunca un N rancio.
 - app/mods/bond-supervisor/model.js: etiquetas españolas de los 6 kinds destructivos, DESTRUCTIVE_CONFIRM_LABEL, normalizeSupervisorStatus, normalizeReport, normalizeReportList (máx 50, conserva el
   orden de la API).
 - app/mods/bond-titlebar/main.js (hallazgo P1 nº2): el badge del botón «Supervisor» acepta "?"" → muestra «?» en tono atenuado con tooltip «no se pudo comprobar si hay propuestas pendientes».
 - tests/ui/mods.test.ts: 3 escenarios nuevos (supervisor-panel-factoria, supervisor-panel-report-open, supervisor-panel-destructive-pending) + 5 tests nuevos (saneo de status/reports, sección
   Factoría, marcado destructivas, badge «?»).

 ### Checks (todos sobre el estado final commiteado)

 - npm run typecheck ✔
 - npm run test:ui ✔ 177/177 (incl. herdr-app check de cada mod)
 - npm test 661/663 — los 2 fallos (hub analysis agent runs with pi…, M-4: analysisArgv…) son preexistentes: verificado con git stash sobre árbol limpio, fallan igual. Sin regresión.

 ### Criterios P3 (lado mío) cumplidos

 - Panel «Factoría»: status + digest + informes con visor, solo lectura ✔ (el digest completo no se duplica: vive en la sección «Vigilia nocturna»; Factoría lleva su resumen con señalizadas contadas
   — decisión registrada).
 - Destructivas: marcado visible en pendiente e histórico, cola como única vía de ejecución ✔.
 - Pulido badge «?» ✔. MCP/CLI fuera según decisión del orquestador — no implementado.

 ### Contratos que cruzan con kevin (bond-orchestrator) — encaje

 - La UI consume GET /supervisor/reports → [{id, title, scope?, created_at}] máx 50 más recientes primero (scope opcional; si viene vacío/ausente lo pinta sin chip) y GET /supervisor/reports/<id> →
   {..., body}; 404/400 se muestran como error de carga, sin más lógica en la UI.
 - Destructivas: espera proposals con kind ∈ {cancel, delete, merge, deliver, budget, stop-loop} y status:"pending" en GET /supervisor/actions?status=all (misma forma que las mecánicas);
   approve/reject por /actions/<id>/approve|reject con 409 si ya decidida (ya manejado desde P1).
 - GET /supervisor/status: usa la forma P0 existente (runs[].supervisable, tickets[], stuck[]); ignora teams.
 - Los items de pulido de kevin (typo del skill, test de persistencia 5/24h, dedupe de eventos supervisor.action) son enteros de su repo.

 ### Riesgos

 - El visor pinta el body como texto plano (sin render markdown) y sin paginar: un informe de ~200KB se pinta entero; aceptable para v1, candidato a pulido.
 - El resumen del digest en Factoría es un puntero a la sección de vigilia (decisión registrada, proposed); si la revisión exige el digest entero allí, es un cambio pequeño.
 - Decisiones registradas: 1 accepted (destructivas en cola, citando el contrato) y 2 proposed (badge «?», puntero del digest) esperando revisión vía /accept.

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 No
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
▀█▄ ▀█▄ bond   plan-ejecucion-supervisor-p3   plan/ejecucion-supervisor-p3 󰙅  󰧑 gufo-qwen4 medium
▄█▀ ▄█▀       󰍛 ━━━━━━━━━━ 43%   ↑3.6M ↓47k   14:58   12:12   +365 -32   51
