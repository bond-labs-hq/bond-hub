---
agent: "kevin"
kind: "pi"
branch: "plan/supervisor-de-la-factoria-p1"
base: "main@d47eb8a"
orchestrator: "user"
started_at: "2026-12-18T15:27:26Z"
finished_at: "2026-12-18T15:51:29Z"
status: "reported"
commits:
  - "3382360 feat(app): conversar con el supervisor desde la consola central (P1)"
decisions:
  - "2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura"
  - "2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek"
---

## Request

**2026-12-18T15:27:26Z**

Implementa SOLO P1 en tu repo usando plan-execute. Plan de solo lectura y progreso a cargo del coordinador. Incluye pruebas de comportamiento y documentación del cambio. Si pasa la verificación estás autorizado a hacer un commit local de tu fase con git-conventional-commit y trailers de proyecto. Si falla o te bloqueas no commitees y explica. Termina con informe de cambios, criterios, pruebas y resultados, riesgos y SHA. Plan aprobado del hub /home/jose/gitrepos/bond-labs-hq/bond-hub/docs/plans/2026-12-18-supervisor-de-la-factoria.md revisión 5f198ea. Trabaja solo en tu worktree. Ejecuta npm run typecheck y npm test, además npm run test:ui en bond-app. No hay script lint. Si necesitas node_modules usa npm ci --ignore-scripts según AGENTS.md. Si aparecen los dos fallos históricos de p3-debt comprueba causa contra base y reporta por separado sin ocultar fallos. No tocar sesiones o configuración reales, usar dobles o hc aislado. Sin push ni PR, no delegues.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/supervisor-de-la-factoria-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

+120      espacio y panel previos (`space.select` + `pane.focus`) — **sin cerrar terminales** ni
 +121      mezclar el supervisor con los agentes del run (el reconciliador de `bond-agents` solo
 +122      gestiona los terminales de los runs). Ocultar y reabrir el lateral conserva la sesión
 +123      viva. Si el ticket u origen desapareció, el tablero vuelve solo a kanban y se avisa.
 +124   En el lateral siguen accesibles las funciones anteriores: estado de la sesión, cola de
 +125   propuestas con Aprobar/Rechazar, vigilia nocturna, sección Factoría e informes.
 +126
   98 **GitHub (D20):** en Ajustes, «Usar mi sesión de gh» guarda en el orquestador el token de
   99 `gh auth token` (base SQLite 0600, como las credenciales de agentes; la API solo dice si
  100 hay credencial y su login). Lanzar un run no pide token: usa ese, que llega al contenedor
  101 por stdin. Sin credencial, el lanzamiento se rechaza y el diálogo lo dice. Si gh no tiene
      ...


 Alright, let me record the decisions in the repository's decision memory (.bond/bond.toml has [decisions]). Non-trivial decisions made in this session:

 1. Place the supervisor's terminal in its own tab via terminal.keep, rather than terminal.show/peek (which replace/overlay the ticket panel) — per the user's coordination message.
 2. A stack-based sidebar + shared signal protocol (bond.supervisor.open + open_handled), and capture/restore of return state including space/pane.

 Should I record one decision covering the P1 interaction design, or two? The user explicitly directed #1 ("revisa que NO haya terminal.peek ni sustitución del panel de Gru por terminal.show"; "El
 retorno tiene que restaurar espacio y terminal previos"). That's user-approved within this conversation → can be marked as confirmed with a quote. The stack/signal design is my own → proposed.

 Let me record two decisions:
 - A: "Colocación del terminal del supervisor en pestaña propia (terminal.keep), sin show/peek" — confirmed_by the user's quote.
 - B: "Lateral alternante con stack agents-body y señal bond.supervisor.open; retorno captura/restaura espacio, panel y tamaños" — proposed (my design), though partially user-directed ("El retorno
   tiene que restaurar espacio y terminal previos, además de tamaños" — that part is confirmed).

 Hmm, let me keep it simple: one decision for the placement + return contract (user-confirmed), and one for the sidebar/signal mechanism (proposed). Use the record_decision tool.

 Also, per AGENTS.md: commits need Agent: and Decision: trailers. The git-conventional-commit skill — I'll read it before committing.

 Furthermore, the decision file goes in docs/decisions/ and gets committed along with the branch ("commitea los ficheros de docs/decisions/ en esta rama"). record_decision writes the file; I'll
 commit it.

 Wait — "No escribas en el plan ni en docs/decisions/runs/" — decision files under docs/decisions/ are fine (runs/ is not allowed).

 Let me check how record_decision behaves in this repo (bond CLI). I'll use the record_decision tool.

 Todo verde y documentado. Registro las decisiones en la memoria del repo:


 record_decision title="Colocación del terminal del supervisor en pestaña propia, sin show/peek" context="P1 del p...
 Recorded 2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek (accepted, decided by agent:pi/kevin) at
 docs/decisions/2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek.md.



 record_decision alternatives="Seguir con el diálogo modal (rechazado por la decisión aprobada 2026-12-18-conversa...
 Recorded 2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura (proposed, decided by agent:pi/kevin) at
 docs/decisions/2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura.md. The user accepts it from the conversation (/accept).


 Both decisions have been recorded. Next, do a final review of the complete diff, run all checks one more time, and then commit via the git-conventional-commit skill.

 First, read the git-conventional-commit skill.

 Reviso el diff completo y leo el skill de commit:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && git -c core.fsmonitor=false status --short && git --no-pager diff --stat

 ... (10 earlier lines, ctrl+o to expand)
  app/mods/bond-supervisor/main.js  | 357 +++++++++++++++++++++++++++++++++-----
  app/mods/bond-supervisor/model.js |  79 ++++++++-
  app/mods/bond-titlebar/main.js    | 114 +++++++++---
  tests/ui/mods.test.ts             | 165 ++++++++++++++++--
  6 files changed, 690 insertions(+), 89 deletions(-)

 Took 0.0s



 [skill] git-conventional-commit (ctrl+o to expand)



 read ~/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1/.agents/skills/git-conventional-commit/references/commit-messages.md


 Now, let me review the complete diff to make sure there are no unintended changes, then run all the checks once more, and after that stage and commit.

 Trailers: Agent: pi/kevin? The record_decision output said "decided by agent:pi/kevin". Herdr pane label — I'm inside a bond worktree. Let me check the environment for the pane label / agent name.
 AGENTS.md says to attach Agent: and Decision: trailers to commits. Agent kind/name from the environment: record_decision used "pi/kevin". Let me check the HERDR environment variables for my own pane
 label.

 Reviso el diff completo antes de commitear:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && git --no-pager diff --no-ext-diff --no-textconv app/layouts/bond.json
 app/mods/bond-titlebar/main.js | head -220

 ... (207 earlier lines, ctrl+o to expand)
 +          // lateral al supervisor y pide la sesión bajo demanda (bond-supervisor la coloca
 +          // en cuanto quede lista; «← Volver» devuelve la disposición previa).
            .child(this.supervisorButton())
        )
        // Window buttons

 Took 0.0s


 The title bar diff looks good. One thing to note: the docstring of supervisorButton got merged into the docstring of openSupervisor — the original supervisorButton's docstring was replaced;
 supervisorButton now sits below openSupervisor without its own doc (no problem).

 Let me quickly check the bond-supervisor diff to see if there are any issues. In particular, check the placement of handleOpenSignal inside refresh and the init section. Also verify there are no
 lingering references to this.seenOpen. After that, run the final full check, stage, and commit.


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && grep -n "seenOpen\|anchorSession" app/mods/bond-supervisor/main.js; git --no-pager diff
 --no-ext-diff --no-textconv app/mods/bond-supervisor/main.js | sed -n '1,140p'

 ... (135 earlier lines, ctrl+o to expand)
 +    const sig = shared(OPEN_KEY) ?? null;
 +    if (sig === null || sig === (shared(OPEN_HANDLED_KEY) ?? null)) return;
 +    setShared(OPEN_HANDLED_KEY, sig);
 +    const ref = openReferenceTicket(shared(RETURN_KEY), shared(SELECTED_TICKET_KEY));
 +    cx.spawn(async (cx) => {

 Took 0.0s


 Looks good. No remnants of seenOpen/anchorSession. Next, run the final full verification (typecheck, unit, ui), then stage and commit.

 Also, re-checking the acceptance criteria: "Ocultar y reabrir conserva la sesión viva (hiding and reopening preserves the live session)" — when the sidebar is hidden (layout.hide agents) and then
 reshown: the mod instance is preserved (a layout block is preserved even when hidden); the session is maintained via hc anyway; reopening → click Supervisor → openPlan place → pane.focus (the
 terminal keeps the pane). ✓

 "Doble clic no duplica (double-click doesn't duplicate)" ✓ (handled key + busy + idempotent POST + place only).

 One more check — bond-agents' SELECTED_TICKET_KEY is "bond.selected_ticket" — matches.

 Also, confirm that the views check entries pass — the full suite has already been run (185 pass), including the new sidebar view.

 Furthermore, confirm that app-install (scripts/app-install.ts) isn't asserting the old layout structure — tests/ui/app-install.test.ts passes in the suite. ✓

 Final run + commit. Trailers: Agent: pi/kevin (from the author info of record_decision). Decision trailer: 2 ids. The commit applies both decisions.

 Message: feat(app): conversar con el supervisor desde la consola central (P1)

 Body: describe. Keep it under 72 characters per line.

 Commit scope: README.md, app/layouts/bond.json, app/mods/bond-supervisor/{main,model}.js, app/mods/bond-titlebar/main.js, tests/ui/mods.test.ts, docs/decisions/*.md (2 files).

 The user has approved: "Si pasa la verificación estás autorizado a hacer un commit local de tu fase con git-conventional-commit y trailers de proyecto. (If it passes verification, you are authorized
 to make a local commit of your phase with git-conventional-commit and project trailers.)" So committing directly is permitted.

 Diff limpio. Verificación final completa y commit:


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && npm run typecheck 2>&1 | tail -1 && HOME=$(mktemp -d) npm test 2>&1 | grep -E "^ℹ
 (tests|pass|fail)" && HOME=$(mktemp -d) npm run test:ui 2>&1 | grep -E "^ℹ (tests|pass|fail)" (timeout 900s)

 ... (2 earlier lines, ctrl+o to expand)
 ℹ pass 663
 ℹ fail 0
 ℹ tests 185
 ℹ pass 185
 ℹ fail 0

 Took 50.1s



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && git -c core.fsmonitor=false status --short --branch --untracked-files=all && git ls-files
 --unmerged && git rev-parse --verify --quiet HEAD && git config core.hooksPath 2>/dev/null; ls .git 2>/dev/null | head -3; git rev-parse --git-dir --git-common-dir

 ... (8 earlier lines, ctrl+o to expand)
 ?? docs/decisions/2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura.md
 d47eb8a526a2996d401a338a386af7140890fc12
 .git
 /home/jose/gitrepos/bond-app/.git/worktrees/plan-supervisor-de-la-factoria-p1
 /home/jose/gitrepos/bond-app/.git

 Took 0.0s


 It's a linked worktree (as expected for bond team). No conflicts, HEAD exists, and there's no custom hooksPath either. I'll check the main repo's hooks directory right away, then stage the reviewed
 files and commit.


 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && ls /home/jose/gitrepos/bond-app/.git/hooks/ | grep -v sample; git --literal-pathspecs add --
 README.md app/layouts/bond.json app/mods/bond-supervisor/main.js app/mods/bond-supervisor/model.js app/mods/bond-titlebar/main.js tests/ui/mods.test.ts
 docs/decisions/2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek.md
 docs/decisions/2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura.md && git --no-pager diff --no-ext-diff --no-textconv --cached --check && git
 --no-pager diff --no-ext-diff --no-textconv --cached --stat

 ... (4 earlier lines, ctrl+o to expand)
  app/mods/bond-titlebar/main.js                     | 114 +++++--
  ...l-supervisor-en-pestana-propia-sin-show-peek.md |  32 ++
  ...ack-de-layout-y-senal-compartida-de-apertura.md |  32 ++
  tests/ui/mods.test.ts                              | 165 +++++++++-
  8 files changed, 754 insertions(+), 89 deletions(-)

 Took 0.0s



 $ cd /home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-app/plan-supervisor-de-la-factoria-p1 && git commit -F - <<'COMMIT_MESSAGE'
 feat(app): conversar con el supervisor desde la consola central (P1)

 El Supervisor deja de ser un diálogo modal (plan 2026-12-18-supervisor P1):
 el lateral derecho es ahora un stack «agents-body» que alterna Agentes y
 Supervisor, y la conversación ocurre en la consola central.

 - bond-titlebar: el botón «Supervisor» captura la disposición previa
   (consola, tamaño del tablero, ticket/run, espacio y panel previos),
   revela la consola, lleva el lateral al supervisor y pide la apertura
   con la señal shared «bond.supervisor.open»; «Agentes» conmuta de vuelta.
 - bond-supervisor: nueva vista «sidebar» con «← Volver» (restaura tamaños,
   espacio y panel previos sin cerrar terminales; si el destino desapareció
   se ofrece la vuelta al tablero). La sesión viva se reutiliza o se inicia
   bajo demanda; el terminal solo se coloca cuando la sesión está lista y
   la vista no ha cambiado: en pestaña propia (terminal.keep), nunca
   sustituyendo el panel del ticket ni como overlay, y sin éxito ficticio.
   Desactivado o sin agente se dice y se guía a Ajustes (que solo se abre a
   petición). La señal se atiende una sola vez (open_handled), también si el
   mod se montó después del clic; el doble clic no duplica.
 - Pruebas de transiciones, navegación y fallos (openPlan, placeAllowed,
   restoreSteps, openReferenceTicket, captureReturnState, vistas del lateral
   con herdr-app check) y recorrido documentado en el README.

 Decision: 2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek
 Decision: 2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura
 Agent: pi/kevin
 COMMIT_MESSAGE
 git --no-pager log -1 --format='%h%n%s' && git -c core.fsmonitor=false status --short --branch

 ... (2 earlier lines, ctrl+o to expand)
  create mode 100644 docs/decisions/2026-12-18-colocacion-del-terminal-del-supervisor-en-pestana-propia-sin-show-peek.md
  create mode 100644 docs/decisions/2026-12-18-lateral-alternante-agentes-supervisor-con-stack-de-layout-y-senal-compartida-de-apertura.md
 3382360
 feat(app): conversar con el supervisor desde la consola central (P1)
 ## plan/supervisor-de-la-factoria-p1

 Took 0.0s


 Commit 3382360 has been created, and the working tree is clean. Next, I'll create the phase report according to plan-execute: source/scope, changes, acceptance criteria and evidence table, risks,
 and the plan is read-only (reporting within the conversation). I'll also mention the p3-debt note: the user confirmed 16/16 on both bases with a temporary HOME; I ran npm test with HOME=$(mktemp -d)
 — 663 passed, no p3-debt failures observed (I hadn't seen them before either; they said they'd been verified — I'll just report that there were no failures).

 Final report in Spanish, concise but complete.

 Commit creado y rama limpia. Informe final de la fase:

 Informe de fase P1 · «Conversación directa y vuelta al trabajo»

 Fuente y alcance. Plan 2026-12-18-supervisor-de-la-factoria (revisión 5f198ea, solo lectura — el coordinador gestiona el progreso). Fase P1, repo bond-app, rama plan/supervisor-de-la-factoria-p1,
 base d47eb8a → SHA 3382360. Autorizado: implementación local + commit si pasaba la verificación; excluidos: push, PR, P2/P3, tocar sesiones/configuración reales.

 ### Cambios

 ┌─────────────────────────────────┬──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┐
 │ Fichero                         │ Cambio                                                                                                                                                           │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ app/layouts/bond.json           │ El lateral agents pasa a columna con el stack agents-body (agents-panel + supervisor-panel, props view:"sidebar"); mismo ancho/límites.                          │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ app/mods/bond-titlebar/main.js  │ Botón Supervisor: sin diálogo modal; captura la disposición previa (bond.supervisor.return: consola, tamaño del tablero, ticket/run, espacio y panel previos vía │
 │                                 │ focused()), revela la consola, conmuta el lateral y emite bond.supervisor.open (timestamp). Botón Agentes conmuta con layout.select. Nuevo captureReturnState    │
 │                                 │ puro y testeable.                                                                                                                                                │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ app/mods/bond-supervisor/main.j │ Vista sidebar (mismo contenido: sesión, cola, vigilia, factoría, informes) con «← Volver» y ✕ (oculta, no cierra). Apertura bajo demanda: openPlan               │
 │ s                               │ (reutilizar/iniciar/desactivado/ocupado), handleOpenSignal con reclamo open_handled (una sola vez, también si el mod se monta tras el clic), referencia de       │
 │                                 │ cambio de vista = selección al pulsar; colocación solo con placeAllowed (sesión lista + panel activo + sin cambio de vista); éxito solo con terminal colocado;   │
 │                                 │ error + «Reintentar»; «← Volver» aplica restoreSteps y avisa si el destino desapareció.                                                                          │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ app/mods/bond-supervisor/model. │ Puros nuevos: sessionReady, openPlan, placeAllowed, openReferenceTicket, restoreSteps; openSessionSteps → pane.focus o terminal.keep en pestaña propia (sin      │
 │ js                              │ terminal.show/peek).                                                                                                                                             │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ tests/ui/mods.test.ts           │ +6 pruebas (185 total) y actualizadas las que fijaban el modal, el layout y los pasos de apertura.                                                               │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ README.md                       │ Recorrido documentado (5 pasos + funciones conservadas).                                                                                                         │
 ├─────────────────────────────────┼──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┤
 │ docs/decisions/                 │ 2 decisiones viajan con la rama: colocación en pestaña propia (aceptada, cita tuya) y mecanismo lateral/señal (propuesta, pendiente de tu revisión).             │
 └─────────────────────────────────┴──────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────┘

 ### Criterios de aceptación y evidencia

 ┌────────────────────────────────────────────────────────────────────────────────────┬─────────────────────┬─────────────────────────────────────────────────────────────────────────────────────────┐
 │ Criterio                                                                           │ Resultado           │ Evidencia                                                                               │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Un clic desde tablero o ticket permite escribir en la sesión correcta al quedar    │ verificado (lógica) │ openPlan/placeAllowed/awaitingOpen + tests; colocación con sesión lista                 │
 │ lista                                                                              │                     │                                                                                         │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Doble clic no duplica                                                              │ verificado          │ señal deduplicada por valor + open_handled + POST idempotente + guarda busy (test       │
 │                                                                                    │                     │ openPlan)                                                                               │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Cambiar de vista durante el arranque prevalece                                     │ verificado          │ referencia de selección al pulsar (openReferenceTicket), placeAllowed(viewSwitched)     │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Ocultar y reabrir conserva la sesión viva                                          │ verificado (lógica) │ openPlan → place con pane.focus; hc conserva la sesión                                  │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Sin éxito ficticio; desactivado/sin agente/error con reintento                     │ verificado          │ placeSession solo anuncia con terminal; openPlan:disabled; test «no hay                 │
 │                                                                                    │                     │ terminal.peek/show»                                                                     │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Volver restaura disposición, espacio y panel, sin cerrar terminales                │ verificado          │ restoreSteps (test: solo select/focus/show/hide/resize)                                 │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ Tipo pestañas/paneles del ticket utilizables                                       │ verificado          │ bond-agents sin cambios; su reconciliador solo gestiona terminales de runs              │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ npm run typecheck                                                                  │ ✅                  │ tsc sin errores                                                                         │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ npm test (HOME temporal)                                                           │ ✅ 663/663          │ sin fallos p3-debt en esta base                                                         │
 ├────────────────────────────────────────────────────────────────────────────────────┼─────────────────────┼─────────────────────────────────────────────────────────────────────────────────────────┤
 │ npm run test:ui                                                                    │ ✅ 185/185          │ incluye herdr-app check de las 4 vistas nuevas del sidebar                              │
 └────────────────────────────────────────────────────────────────────────────────────┴─────────────────────┴─────────────────────────────────────────────────────────────────────────────────────────┘

 ### Riesgos y pendiente

 - Verificación visual pendiente en ventana real (no tocada, según encargo): el stack agents-body, terminal.keep del supervisor cuando el espacio mostrado es el de un run, y el foco de pane.focus en
   el retorno. Son los tres puntos a mirar primero en una sesión aislada.
 - «Destino desaparecido»: la detección se apoya en el auto-retorno a kanban de bond-board + captura de bond.supervisor.return; si el espacio muere entre el clic y «Volver», se avisa y se restaura lo
   que exista.
 - La segunda decisión (lateral-alternante-...) queda propuesta para tu revisión.

 Siguiente paso recomendado: revisión técnica del diff d47eb8a..3382360 (un clic basta: «aprueba P1» o «pide cambios»). Ya está commiteado localmente; no hay push ni PR de mi parte.

────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
 S
────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────────
▀█▄ ▀█▄ bond   plan-supervisor-de-la-factoria-p1   plan/supervisor-de-la-factoria-p1 󰙅  󰧑 gufo-qwen4 medium
▄█▀ ▄█▀       󰍛 ━━━━━━━━━━ 88%   ↑16.6M ↓96k   24:24   19:01   +744 -143   110
