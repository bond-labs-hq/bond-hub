---
agent: "stuart"
kind: "pi"
branch: "plan/ejecucion-supervisor-p2-rev"
base: "main@8002f4d"
orchestrator: "user"
started_at: "2026-12-18T12:10:19Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-12-18T12:10:19Z**

Revisa la fase P2 del supervisor (vigilia nocturna autónoma): SOLO el diff main..plan/ejecucion-supervisor-p2 (bond-orchestrator b0dfdee; bond-app 8656254), contra los criterios de P2 del plan y el contrato fijo. En tu worktree: git checkout --detach plan/ejecucion-supervisor-p2 (npm ci --ignore-scripts si falta). PROHIBIDO commitear: informe únicamente.

CONTRATO P2: settings + 'vigilia': { enabled:false, interval_minutes:60 (15-720), max_actions_per_night:10 (1-50) }, 400 fuera de rango; la vigilia exige el on/off global. GET /api/v1/supervisor/vigilia -> { enabled, running, last_run_at, next_run_at, actions_in_night, skipped_runs:[{run_id,reason}], digest }. POST /vigilia/now -> manual, 409 si hay despertar en curso, 400 si supervisor apagado globalmente. POST /vigilia/actions { kind, run_id, reason } con guardas SERVER-SIDE: solo nudge/relaunch/resume (destructivo 400); solo tickets supervisable=true (resto 400); tope 5/24h por run Y tope noche 12h -> 429; backoff 3 fallos consecutivos del mismo run -> skipped el resto de la noche; actor 'vigilia' en supervisor.action. Ciclo automático con timer (interval_minutes), detector reutilizando primitivas (getClosedAgents, stuck.ts, estados de run), brief acotado al agente supervisor, digest persistido + enviado al chat vía hc, destructivas SIEMPRE señalizadas nunca ejecutadas (aunque YOLO). Topes/backoff/digest sobreviven reinicios.

bond-orchestrator — revisar: corrección de las guardas (¿son de verdad server-side y no se pueden saltar?; ¿el 400 de no-supervisable mira el flag real del ticket?); timer (¿se limpia al apagar el supervisor / en stop()? ¿fuga si cambia el intervalo?); backoff y topes persistidos; detector (¿reimplementa mecánicas o reutiliza?); el despertar espera al agente con tope — ¿qué pasa si hc no responde?; digest (¿incluye siempre las señalizadas?); skill ampliado (¿superficie de vigilia y regla dura?); seguridad (token, permisos 0600). Tests: ¿cubren validación settings, 400 no-supervisable, 400 destructivo, 429 noche, backoff, 409 en curso, digest con señalizadas? Ejecuta npm run typecheck y npm test (esperado 763/765; 2 p3-debt preexistentes no cuentan).

bond-app — revisar: sección vigilia en ajustes contra el contrato (rangsos validados también en cliente); estado y «Despertar ahora» (409 manejado); digest visible con destructivas destacadas; sin kinds destructivas tratables; P0/P1 sin ruptura. Ejecuta npm run typecheck, npm run test:ui (esperado 172/172) y npm test (661/663).

Cruce: forma del objeto digest (kevin lo declaró: { generated_at, trigger, issues, executed, failed, pending_proposals, flagged_destructive, skipped_runs, notes }); campo actions_in_night; 409 de /vigilia/now con mensaje que case la UI.

Entrega: veredicto APROBADA o CAMBIOS_REQUERIDOS con hallazgos numerados (fichero:línea, gravedad, qué exigir). No commitees nada.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/ejecucion-supervisor-p2-rev del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond-orchestrator (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-ejecucion-supervisor-p2-rev). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


