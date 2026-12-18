---
agent: "stuart"
kind: "pi"
branch: "plan/ejecucion-supervisor-p3-rev"
base: "main@aeb9196"
orchestrator: "user"
started_at: "2026-12-18T13:11:04Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-12-18T13:11:04Z**

Revisa la fase P3 del supervisor (paridad con la UI + pulido): SOLO el diff main..plan/ejecucion-supervisor-p3 (bond-orchestrator 02a1932; bond-app 2e8ec86), contra los criterios de P3 del plan y el contrato. En tu worktree: git checkout --detach plan/ejecucion-supervisor-p3 (npm ci --ignore-scripts si falta). PROHIBIDO commitear: informe únicamente.

CONTRATO P3:
- Informes: POST /api/v1/supervisor/reports { title<=200, body markdown<=200KB, scope? } -> 201 { id, title, scope, created_at }, persiste en <dataDir>/supervisor/reports/ + evento supervisor.report; GET /reports (lista máx 50 recientes); GET /reports/<id> con body; 400 vacíos/tamaño, 404 id inexistente. Skill ampliado (guardar informes además del chat).
- Destructivas con confirmación: POST /actions acepta 'cancel','deliver','stop-loop' SOLO como propuesta pending (nunca auto-ejecutadas, ni YOLO ni vigilia); delete/merge/budget sin primitiva -> 400 al proponer. Aprobar = confirmación humana explícita y ejecuta la primitiva existente; 409 si ya decidida; auditoría actor 'user'. En /vigilia/actions los destructivos siguen 400 (señalizadas en digest).
- Panel: sección «Factoría» (GET /supervisor/status + último digest + lista/visor de informes), solo lectura.
- Pulido: badge «?» o oculto con fallo de red (no N rancio); typo «si las proposals» del skill; test de persistencia del tope 5/24h tras re-instanciar; con YOLO un solo evento supervisor.action por acción.
- FUERA (decisión del orquestador): MCP/CLI. No penalices su ausencia.

bond-orchestrator: corrección de informes (persistencia, límites, paths — ¿path traversal en scope/id?), subconjunto destructivo ejecutable (¿cancel/deliver/stop-loop usan primitivas reales del orquestador? ¿delete/merge/budget dan 400?), destructive:boolean en las acciones, YOLO un evento, pulido. Tests: ¿cubren reports CRUD+límites, destructiva propuesta->approve ejecuta, 400 sin primitiva, destructiva no ejecutable en vigilia/YOLO, tope tras reinicio? Ejecuta npm run typecheck y npm test (esperado 782/784; 2 p3-debt preexistentes no cuentan).

bond-app: etiqueta destructiva en pendiente e histórico (consume destructive:boolean), visor de informes, sección Factoría solo lectura, badge «?» en fallo, P0-P2 sin ruptura. Ejecuta npm run typecheck, npm run test:ui y npm test (661/663).

Entrega: veredicto APROBADA o CAMBIOS_REQUERIDOS con hallazgos numerados (fichero:línea, gravedad, qué exigir). No commitees nada.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/ejecucion-supervisor-p3-rev del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond-orchestrator (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-ejecucion-supervisor-p3-rev). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


