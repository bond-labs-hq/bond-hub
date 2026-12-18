---
agent: "stuart"
kind: "pi"
branch: "plan/ejecucion-supervisor-p0-rev2"
base: "main@8b765d3"
orchestrator: "user"
started_at: "2026-12-18T11:15:21Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-12-18T11:15:21Z**

Segunda ronda de revisión de P0 (la ronda 1 dio CAMBIOS_REQUERIDOS en bond-orchestrator y aprobación-condicionada en bond-app; el dev ya corrigió). Revisa SOLO si los arreglos son correctos y completos, y que no hayan roto nada. En tu worktree: git checkout --detach plan/ejecucion-supervisor-p0 (npm ci --ignore-scripts si falta). PROHIBIDO commitear: informe únicamente.

Commits a revisar: bond-orchestrator 04f8bd5 «fix(supervisor): guard concurrent start, drop finished runs from status» sobre 3541199; bond-app 2c0a5b6 «fix(app): guard supervisor save and mark model as pi-only» sobre 87fb547.

Comprobar en bond-orchestrator (arreglos exigidos ronda 1):
1. [ALTO] carrera de start(): guarda this.starting — dos POST concurrentes a /api/v1/supervisor/session/start deben crear UN solo terminal (el segundo recibe starting); ¿hay test de la carrera? ¿la guarda cubre también el arranque tras un error previo (¿se limpia starting en el catch/finally)?
2. [MEDIO] runs finished/cancelled fuera del status agregado.
3. [MEDIO] test de reconstrucción tras reinicio (manager nuevo mismo dataDir: re-encuentra terminal vivo, startedAt/error persistidos).
4-6 [BAJO] startedAt conservado con terminal muerto y sin stale en el catch; AGENTS.md con 0600; supervisor_terminal eliminado.
Verificación propia: npm run typecheck y npm test (726/728 esperado; los 2 fallos p3-debt preexistentes no cuentan).

Comprobar en bond-app:
1. [MEDIO] guardar bloqueado mientras los ajustes no se cargan con éxito (sin borrado silencioso con defaults).
2. [MEDIO] campo «Modelo» etiquetado/deshabilitado pi-only.
3-4 [BAJO] canStartSession usada; opción «sin agente» en la UI.
Verificación propia: npm run typecheck, npm run test:ui (158/158 esperado) y npm test (los 2 fallos p3-debt si tocan, preexistentes).

Cruce entre repos (declarado por los devs): POST /session/start puede responder 200 con status:'starting' y terminal:null cuando hay start en vuelo — ¿la UI de dave lo tolera?; agent:null aceptado por PUT /settings para «sin agente».

Entrega: veredicto APROBADA o CAMBIOS_REQUERIDOS con hallazgos numerados (fichero:línea, gravedad, qué exigir). No commitees nada.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/ejecucion-supervisor-p0-rev2 del hub bond-hub; commitea solo en ese repo. En la misma rama: kevin en repos/bond-orchestrator (/home/jose/.herdr/worktrees/bond-hub-c6a58bd/repos-bond-orchestrator/plan-ejecucion-supervisor-p0-rev2). Lo que cruce de un repo a otro (contratos, API, tipos) tiene que encajar con lo suyo: dilo en tu informe.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


