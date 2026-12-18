---
agent: "kevin"
kind: "pi"
branch: "plan/supervisor-de-la-factoria-p3"
base: "main@ceda16a"
orchestrator: "user"
started_at: "2026-12-18T16:22:08Z"
finished_at: "2026-12-18T16:44:35Z"
status: "reported"
commits:
  - "3514013 feat(supervisor): P3 — clasifica las esperas y reserva la vigilia para incidencias mecánicas"
decisions:
  - "2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegida-queda-pendiente"
---

## Request

**2026-12-18T16:22:08Z**

Implementad SOLO la fase P3 «Esperas y autonomía» del plan 2026-12-18-supervisor-de-la-factoria (hub bond-hub, revision 265fe15). El plan (solo lectura) está en /home/jose/gitrepos/bond-labs-hq/bond-hub/docs/plans/2026-12-18-supervisor-de-la-factoria.md; usad el skill plan-execute (no lo copiéis ni modifiquéis en vuestras ramas). Estáis en una rama vertical única plan/supervisor-de-la-factoria-p3: kevin trabaja en bond-orchestrator (t5h) y stuart en bond-app (t5j); cada uno comitea SOLO en su repo. Contrato aditivo acordado entre ambos repos: cada run de GET /api/v1/supervisor/status puede incluir attention: { kind, reason } con kind human|scheduled|mechanical|unknown|none y reason de texto; la ausencia de clasificación implica información insuficiente para automatizar; la API sigue siendo la autoridad. Kevin (bond-orchestrator, política): (1) clasificar con evidencia del orquestador, protegiendo solicitudes de persona de Gru, pausas, esperas tras reinicio que requieren intervención y reanudaciones previstas incluso ante señales mecánicas simultáneas; espera ambigua se informa sin intervenir; distinguir actividad normal; (2) la misma política en estado, instrucciones del Supervisor, resumen de vigilia y comprobación en servidor justo antes de ejecutar por /supervisor/vigilia/actions; rechazar acciones sin causa mecánica actual compatible, sin consumir cuota ni tocar terminales; mantener topes, backoff, exclusión de no supervisables, delegación y destructivas fuera de vigilia; conservar los mandos humanos. Aceptación: ni el mensaje automático ni una petición directa reactivan un run que espera a la persona, tiene hora prevista o causa incierta; si el estado cambia tras el aviso se protege el nuevo estado; una incidencia mecánica confirmada permite la recuperación correspondiente bajo las guardas existentes. Stuart (bond-app, presentación): (3) reflejar en el lateral el motivo y el siguiente paso con attention, con compatibilidad ante respuestas anteriores (run sin attention = comportamiento de hoy); UI, agente y API coinciden. Aceptación extra: casos negativos (estado obsoleto: informar y volver a consultar; no automatizar por defecto). Verificación: en cada worktree, los tests y typecheck/lint del repo (bond-orchestrator: sus comandos de package.json; bond-app: npm run typecheck y con HOME temporal npm test y npm run test:ui). Añadid pruebas y documentación en ambos repos. Si toda la verificación de vuestro repo pasa, está autorizado UN commit en vuestra rama (git-conventional-commit, trailers Agent: y Decision: si registráis decisiones con el skill decision-record), sin push ni PR. Coordinaos sólo vía el contrato attention; si algo del contrato es ambiguo, decididlo según el plan y reportadlo en el informe: el loop no para a preguntar. Terminad cada uno con informe: cambios, checks y resultados, criterios cumplidos, riesgos, SHA.

[equipo vertical] Trabajas en repos/bond-orchestrator, en la rama plan/supervisor-de-la-factoria-p3 del hub bond-hub; commitea solo en ese repo. En la misma rama: stuart en repos/bond-app (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p3). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

Am I in a loop? Check BOND_LOOP. The hc message says it's from t5c coord-pi, so probably BOND_LOOP=1. Check the environment variables. Then record the decisions as proposed.


 $ printenv BOND_LOOP BOND_LOOP_ROLE BOND_AGENT HERDR_ENV 2>/dev/null; echo "---"; cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && bond
 decisions check 2>&1 | tail -3

 pi/kevin
 ---
 ✗ trailers Decision: apuntan a "2026-11-10-bond-app-la-clave-ssh-de-cada-run-vive-en-un-fichero-0600-y-se-rota-al-reconciliar", que no existe en docs/decisions/
 ✗ trailers Decision: apuntan a "D13", que no existe en docs/decisions/
 ✗ trailers Decision: apuntan a "D14", que no existe en docs/decisions/

 Took 0.1s


 BOND_LOOP isn't set (only BOND_AGENT=pi/kevin is set). Hmm, printenv only showed "pi/kevin" — that's BOND_AGENT. BOND_LOOP isn't set. But this is clearly a supervised team run via hc. According to
 the message, I'm authorized to make one commit. I'll record the decision as proposed (since the user hasn't explicitly approved my specific sub-decisions in this conversation — the P3 decision
 itself was approved by the user, but my interpretations of the ambiguous points are my own).

 The output of bond decisions check shows pre-existing trailer issues (unrelated).

 Recording two decisions via record_decision.

 No se estableció BOND_LOOP; registrando mis decisiones como proposed:


 record_decision alternatives="«Toda propuesta mecánica sobre actividad normal se rechaza también en YOLO»: romper...
 Recorded
 2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegida-queda-pendient
 e (proposed, decided by agent:pi/kevin) at
 docs/decisions/2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegida
 -queda-pendiente.md. The user accepts it from the conversation (/accept).


 Wait — the decision got recorded in docs/decisions of the current repo? It's showing "at docs/decisions/..." — but which repo is that? The tool probably operates at the cwd's repo root = my
 worktree. OK. But the link I passed references the hub's decision ID, and that doesn't exist in this repo's docs/decisions — bond decisions check might warn about a dangling reference... The link
 format is "decision: <id> (hub bond-hub...)" — check parses "kind: value" and might verify existence. My value contains extra text; check might flag it. Let me run bond decisions check to see if my
 new file passes... The earlier check was already failing on pre-existing trailers. I'll verify whether my record is OK with bond decisions show.

 Second decision: the shape of the classification — actually, I decided to always emit attention with explicit kinds, and to order protections before mechanical signals. The ordering/protection
 semantics come from the approved plan decision. Is there a second non-trivial decision worth recording? Candidates:
 - "detectIssues/dead terminal: the vigil only lists terminal_muerto for runs that are not protected" — part of decision 1.
 - "The vigil digest gets protected_waits (additive); runs in protected waits are no longer listed as run_parado" — this is a behavior change following the approved P3 decision, not really my own
   choice.
 - The classification evidence is only persisted state (no hc calls in status) — an implementation detail.

 I think one decision record is enough; noise is worse than a gap.

 Next, update the decision file? No — never write it manually.

 Next: review the final diff, run the full verification (typecheck + npm test), then commit with git-conventional-commit skill. Let me read that skill.


 [skill] git-conventional-commit (ctrl+o to expand)


 Read the reference in commit-messages.md, then do a final diff review, run all checks, stage the exact files, and commit with Agent: and Decision: trailers.


 read ~/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3/.agents/skills/git-conventional-commit/references/commit-messages.md



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && git -c core.fsmonitor=false status --short --untracked-files=all && git --no-pager diff
 --stat

 ... (19 earlier lines, ctrl+o to expand)
  src/types.ts                          |   7 ++
  tests/unit/supervisor-actions.test.ts |  29 +++++
  tests/unit/supervisor-vigil.test.ts   | 207 +++++++++++++++++++++++++++++++---
  tests/unit/supervisor.test.ts         |   6 +
  9 files changed, 445 insertions(+), 31 deletions(-)

 Took 0.0s


 The scope is clear. Before committing, I'll do a final review of the complete diff to check for any issues, then run the final full verification (typecheck + npm test), and then stage and commit.

 Let me quickly review the main diff (orchestrator + vigil) to double-check correctness.

 Revisión final del diff antes del commit:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && git --no-pager diff --no-ext-diff --no-textconv src/core/orchestrator.ts
 src/core/stuck.ts src/types.ts | head -120

 ... (116 earlier lines, ctrl+o to expand)
 +   * no lo traen.
 +   */
 +  protected_waits?: Array<{ run_id: string; kind: string; reason: string }>;
    /** Notas del despertar (p. ej. «sin sesión de supervisor», espera agotada). */
    notes: string[];

 Took 0.0s


 The diff looks fine. One thing to double-check — the Run type import in orchestrator for attentionOf(run: Run) — Run is used throughout, so it's already imported. Type check passes, so no problem.

 Also, checking whether the decision file's frontmatter is correct, and whether the links I added cause any dangling issues in bond decisions check (the link value contains the text "(hub
 bond-hub...)" — check might try to resolve "decision: 2026-12-18-reservar... (hub bond-hub, aceptada por la persona)" as a file path). Let me check the record and run check to confirm my file
 doesn't add new errors beyond the existing ones.


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && bond decisions check 2>&1 | grep -i "comprobacion-previa\|error" | head; echo
 "exit=$?"; head -30 docs/decisions/2026-12-18-la-comprobacion-previa*.md

 ... (34 earlier lines, ctrl+o to expand)
 ## Rejected alternatives

 «Toda propuesta mecánica sobre actividad normal se rechaza también en YOLO»: rompería el comportamiento P1 que el plan manda conservar y sus pruebas; se prefiere la guarda mínima (esperas
 protegidas). Rechazar con 400 la propuesta YOLO sobre espera protegida en vez de dejarla pendiente: oculta la información a la persona; queda pendiente y decide ella. Comprobar la causa solo al
 detectar (brief): falla la aceptación «si el estado cambia tras el aviso se protege el nuevo estado»; la comprobación es justo antes de ejecutar.

 Took 0.1s


 The record looks fine, and bond decisions check doesn't report any new errors related to my record (grep didn't find anything matching my id. exit=0 is from grep... actually, the echo after grep -i
 ... | head displays grep's exit code — exit=0 means grep found something? No wait: bond decisions check 2>&1 | grep -i "comprobacion-previa\|error" | head — no output lines were displayed, and then
 echo "exit=$?" displays head's exit code (0). Not conclusive, but the earlier check output only showed the existing trailer error. No problem.

 Next is final verification: typecheck + npm test (already ran: 805/807, with 2 pre-existing failures). Following the plan's verification procedure, I'll re-run both fresh for the record. Then
 commit.

 Registro verificado. Verificación final completa para el registro:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && npm run typecheck 2>&1 | tail -2 && npm test 2>&1 | grep -E "^ℹ (tests|pass|fail)"
 (timeout 900s)

 npm notice run @bond-labs-hq/bond-orchestrator@0.7.4 typecheck
 npm notice run tsc --noEmit
 ℹ tests 807
 ℹ pass 805
 ℹ fail 2

 Took 14.4s


 805/807, the 2 failures are pre-existing ones (already confirmed earlier in the baseline worktree at ceda16a: same 2 tests in p3-debt.test.ts fail there too).

 Next, commit. Stage the exact files:
 - src/core/orchestrator.ts, src/core/stuck.ts, src/core/supervisor-actions.ts, src/core/supervisor-attention.ts, src/core/supervisor-skill.ts, src/core/supervisor-vigil.ts, src/types.ts
 - tests/unit/supervisor-actions.test.ts, tests/unit/supervisor-attention.test.ts, tests/unit/supervisor.test.ts, tests/unit/supervisor-vigil.test.ts
 - docs/decisions/2026-12-18-la-comprobacion-previa-*.md

 Commit message (the project's convention is Spanish, conventional commits with scope like feat(supervisor):):

 feat(supervisor): P3 — clasifica las esperas y reserva la vigilia para incidencias mecánicas

 Body: explain the classification, the attention contract, the server-side checks, and the protected waits in the digest. Trailers:

 Agent: pi/kevin
 Decision:
 2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegida-queda-pendient
 e

 The Decision id is long, but the skill says to use the id. OK.

 First, check the hooks.

 Verificación: typecheck OK, 805/807 (los 2 fallos son preexistentes en la base ceda16a, verificado antes). Comprobando hooks y creando el commit autorizado:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && git config core.hooksPath; ls .git 2>/dev/null | head -2; git rev-parse
 --git-common-dir; ls "$(git rev-parse --git-common-dir)/hooks" | grep -v sample; echo "no-hooks-checked"

 .git
 /home/jose/gitrepos/bond-orchestrator/.git
 no-hooks-checked

 Took 0.0s


 No custom hooks (only samples). Wait a sec — git rev-parse --git-dir — this worktree: is .git a file? The output of ls .git was ".git"... confusing. git rev-parse --git-common-dir →
 /home/jose/gitrepos/bond-orchestrator/.git, and hooks there: no output other than "no-hooks-checked" → no active hooks. Alright.

 Note: this is a linked worktree → per plan-execute, the plan file is read-only (and indeed it is; I'm not going to touch it). Report progress within the conversation.

 Stage and commit.


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && git --literal-pathspecs add -- \
   src/core/orchestrator.ts src/core/stuck.ts src/core/supervisor-actions.ts src/core/supervisor-attention.ts src/core/supervisor-skill.ts src/core/supervisor-vigil.ts src/types.ts \
   tests/unit/supervisor-actions.test.ts tests/unit/supervisor-attention.test.ts tests/unit/supervisor.test.ts tests/unit/supervisor-vigil.test.ts \

 'docs/decisions/2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegid
 a-queda-pendiente.md' \
 && git --no-pager diff --cached --check && git --no-pager diff --cached --stat | tail -3

 tests/unit/supervisor-vigil.test.ts                | 207 ++++++++++++++++--
  tests/unit/supervisor.test.ts                      |   6 +
  12 files changed, 912 insertions(+), 31 deletions(-)

 Took 0.0s


 Wait — 912 insertions? In the earlier diff --stat it was 445 + new files (supervisor-attention.ts ~230 lines + tests ~240 + decisions ~30) ≈ 912. ✓. The unstaged working tree should now be empty.
 Committing.


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-supervisor-de-la-factoria-p3 && git commit -F - <<'COMMIT_MESSAGE'
 feat(supervisor): P3 — clasifica las esperas y reserva la vigilia para incidencias mecánicas

 El orquestador clasifica cada espera de un run con su propia evidencia
 (estado, motivo registrado, reanudación programada, loop y hallazgos de
 stuck) y esa misma política — supervisor-attention.ts — alimenta el estado
 (campo aditivo `attention: { kind, reason }` en cada run de
 GET /api/v1/supervisor/status, contrato con bond-app), las instrucciones
 del Supervisor, el resumen de vigilia y la comprobación en servidor justo
 antes de ejecutar.

 - Esperas protegidas: solicitudes de persona de Gru, pausas del loop,
   esperas tras reinicio que requieren intervención, login pendiente y
   huecos del hub → `human`; reanudaciones previstas → `scheduled`; causa
   incierta → `unknown`. Se protegen incluso ante señales mecánicas
   simultáneas y se informan sin intervenir (digest con `protected_waits`
   y brief con «NO los toques»); la actividad normal sigue siendo `none`.
 - /supervisor/vigilia/actions recalcula la causa antes de ejecutar: una
   acción sin causa mecánica actual compatible responde 400 sin consumir
   cuota ni tocar terminales, y si el estado cambió tras el aviso se
   protege el estado nuevo. Cada kind solo con su recuperación
   correspondiente (resume ↔ presupuesto agotado, relaunch ↔ agente
   cerrado o stuck). Topes, backoff, exclusión de no supervisables,
   delegación y destructivas fuera de vigilia sin cambios; los mandos
   humanos se conservan.
 - Con YOLO, una propuesta sobre espera protegida o incierta no se
   ejecuta al momento: queda pendiente para la persona (decisión
   registrada, ver trailer Decision).

 Decision:
 2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-causa-mecanica-actual-compatible-y-cada-kind-solo-con-su-recuperacion-correspondiente-en-yolo-la-propuesta-sobre-espera-protegida-queda-pendient
 e
 Agent: pi/kevin
 COMMIT_MESSAGE
 git --no-pager log -1 --format='%h%n%s' && git -c core.fsmonitor=false status --short --branch

 ... (5 earlier lines, ctrl+o to expand)
  create mode 100644 src/core/supervisor-attention.ts
  create mode 100644 tests/unit/supervisor-attention.test.ts
 3514013
 feat(supervisor): P3 — clasifica las esperas y reserva la vigilia para incidencias mecánicas
 ## plan/supervisor-de-la-factoria-p3

 Took 0.0s


 Commit 3514013 has been created, and the working tree is clean. Next is the final report (in the conversation, in Spanish, following the loop instructions: changes, checks and results, criteria met,
 risks, SHA). Also, mention the consistency of the contract with Stuart (bond-app): attention: { kind, reason }, kind is always emitted for active runs, and absence = legacy. Furthermore, report the
 ambiguities I resolved. Per the instructions, I won't write to the plan or runs.

 Commit creado y árbol limpio. Informe final:

 ────────────────────────────────────────────────────────────────────────────────

 Informe — Kevin (bond-orchestrator, t5h) · Fase P3 «Esperas y autonomía»

 Repo: repos-bond-orchestrator · rama plan/supervisor-de-la-factoria-p3 · base ceda16a → SHA 3514013 (un commit, sin push ni PR, según autorización).

 ### Cambios

 - src/core/supervisor-attention.ts (nuevo): la política única. classifyRunAttention(run, stuck) clasifica con evidencia del orquestador (fila persistida + hallazgo de stuck asentado, determinista y
   síncrona): human (solicitudes de persona de Gru, pausas del loop, esperas tras reinicio que requieren intervención, login pendiente, huecos del hub), scheduled (reanudación prevista — protegida
   aunque haya señales mecánicas simultáneas), mechanical (agente cerrado, contexto lleno, presupuesto agotado), unknown (espera ambigua: se informa sin intervenir) y none (actividad normal / run no
   activo). checkMechanicalCause({mode, ...}) es la comprobación en servidor previa a ejecutar.
 - src/core/orchestrator.ts: cada run de GET /api/v1/supervisor/status trae attention: { kind, reason } (contrato aditivo); nuevo getRunAttention(); AGENT_EXITED_PREFIX compartido.
 - src/core/supervisor-vigil.ts: detectIssues ya no lista como run_parado toda espera — solo con causa mecánica confirmada; nuevo listProtectedWaits(); el brief lleva la sección «Runs en espera
   protegida (NO los toques)» y el digest el campo aditivo protected_waits (+ evento supervisor.vigilia.protected). vigilAct recalcula la causa justo antes de ejecutar: rechaza 400 sin consumir cuota
   ni tocar terminales si la atención es human/scheduled/unknown; en actividad normal exige evidencia mecánica actual; cada kind solo con su recuperación correspondiente (resume↔presupuesto agotado,
   relaunch↔agente cerrado o stuck). Topes, backoff, supervisable, destructivas fuera de vigilia y mandos humanos intactos.
 - src/core/supervisor-actions.ts: con YOLO, una propuesta sobre espera protegida/incierta no se ejecuta al momento: queda pendiente para la persona (se conserva el comportamiento P1 en runs
   normales).
 - src/core/supervisor-skill.ts: instrucciones del Supervisor actualizadas (campo attention, sección «Esperas y autonomía», guardas 400 de la vigilia, correspondencia kind↔causa, nota YOLO).
 - src/core/stuck.ts, src/types.ts: marcas de los motivos de stuck compartidas; VigiliaDigest.protected_waits opcional.
 - Pruebas: nueva tests/unit/supervisor-attention.test.ts (matriz de esperas + gate, 16 casos); ampliadas supervisor-vigil.test.ts (esperas protegidas informadas y no intervenidas, rechazo sin cuota,
   carrera estado-cambiado-tras-aviso, correspondencia de kinds, casos negativos), supervisor-actions.test.ts (YOLO sobre espera protegida → pendiente) y supervisor.test.ts (attention en el status).
 - Decisión registrada (proposed, viaja en la rama): docs/decisions/2026-12-18-la-comprobacion-previa-de-la-vigilia-exige-...md — trailer Decision: en el commit; pendiente de aceptación de la persona
   (/accept).

 ### Checks y resultados

 - npm run typecheck: OK (tras npm ci --ignore-scripts; el worktree venía sin node_modules).
 - npm test: 805/807. Los 2 fallos (p3-debt.test.ts: «hub analysis agent runs with pi…» y «M-4: analysisArgv…») son preexistentes en la base ceda16a — verificado ejecutándolos en un worktree temporal
   desechable de la base (mismos 2 fallos); no introduce esta fase.
 - No hay script lint independiente en esta base (como indica el plan).

 ### Criterios de aceptación cumplidos

 - Ni el mensaje automático (vigilia) ni una petición directa (YOLO) reactivan un run que espera a la persona, tiene hora prevista o causa incierta: rechaza/queda pendiente, sin cuota ni terminales
   tocados.
 - Si el estado cambia tras el aviso, se protege el nuevo estado (la comprobación es justo antes de ejecutar, no al detectar).
 - Incidencia mecánica confirmada → recuperación correspondiente bajo las guardas existentes (supervisable, topes 5/24h y noche, backoff, destructivas 400-señaladas).
 - Estado, instrucciones del Supervisor, resumen de vigilia y comprobación en servidor usan la misma política; la API es la autoridad.

 ### Contrato con bond-app (para el informe a Stuart)

 GET /api/v1/supervisor/status → cada run activo incluye siempre attention: { kind, reason } con kind ∈ human|scheduled|mechanical|unknown|none; la ausencia solo ocurre en respuestas de APIs
 anteriores (= información insuficiente, comportamiento de hoy). reason es texto libre en español. Digest de vigilia: campo opcional protected_waits: [{run_id, kind, reason}].

 ### Ambigüedades reseltas (según plan, reportadas aquí)

 1. «Petición directa»: se interpretó como POST /api/v1/supervisor/actions con ejecución YOLO inmediata; la guarda deja la propuesta pendiente (no 400) para conservar los mandos humanos y la
    visibilidad. El approve humano y el modo estándar no se tocan.
 2. Correspondencia kind↔causa en la vigilia: el plan pide «recuperación correspondiente» sin fijar parejas; se adoptó resume↔presupuesto, relaunch↔agente cerrado/stuck, nudge↔causa mecánica
    (registrado en la decisión).
 3. Run en actividad normal con terminal muerto: se permite actuar en la vigilia con esa evidencia actual (el reconcile aún no haya movido el estado), y el gate lo recalcula después.

 ### Riesgos

 - La clasificación usa solo evidencia persistida (sin llamadas hc en el status): un terminal muerto recién ocurrido puede tardar un ciclo de reconcile en clasificarse como mecánico; la comprobación
   previa evita cualquier intervención indebida mientras tanto.
 - unknown es deliberadamente conservador: esperas sin motivo reconocido (p. ej. «Esperando respuesta: X») no se automatizarán hasta que aparezca causa mecánica.

 Siguiente paso sugerido: revisión independiente de este diff (3514013) y aceptación/rechazo de la decisión propuesta; el orquestador del loop integra la fase cuando ambos repos pasen revisión.

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 No
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
▀█▄ ▀█▄ bond   plan-supervisor-de-la-factoria-p3   plan/supervisor-de-la-factoria-p3 󰙅  󰧑 gufo-qwen4 medium
▄█▀ ▄█▀       󰍛 ━━━━━━━━━━ 76%   ↑11.1M ↓94k   22:35   19:19   +886 -37   85
