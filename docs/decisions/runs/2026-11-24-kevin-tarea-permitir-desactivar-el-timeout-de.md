---
agent: "kevin"
kind: "pi"
branch: "team/timeout-opcional"
base: "main@fed1267"
orchestrator: "pi"
started_at: "2026-11-24T15:58:56Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-11-24T15:58:56Z**

Tarea: permitir desactivar el timeout de los tickets y que ese sea el comportamiento por defecto (decidido con el usuario: timeout_minutes = 0 significa SIN timeout, y es el default; un run sin timeout no se mata en NINGUN estado, tampoco en queued: se queda en el estado que quede; lo único que puede terminarlo es el presupuesto o una acción explícita).

Ficheros a tocar (SOLO estos; el usuario está revisando el diseño en paralelo):
- src/core/watchdog.ts: si ticket.timeout_minutes <= 0, saltar tanto el chequeo de timeout de cola (el bloque 'queued timeout', quitando el fallback actual de 120_000 ms) como el de ejecución.
- src/db/ticket-repo.ts: default de timeout_minutes 20 -> 0 en create; la validación de create y de update debe aceptar 0 (rechazar negativos, NaN e infinito). Mensaje de error actualizado.
- src/db/database.ts: DEFAULT 20 -> DEFAULT 0 en el schema de tickets.
- src/types.ts: documentar en los comentarios que 0 = sin timeout.
- tests/unit/watchdog.test.ts y tests/unit/database.test.ts: actualizar defaults esperados y añadir un test: un run activo con timeout_minutes 0 (en running Y en queued, pasado cualquier plazo) nunca lo termina el watchdog.

NO TOCAR bajo ningún concepto: app/** (el usuario está editando la UI en paralelo), docs/design-review/**. La UI (input del diálogo de alta) se adaptará después.

Verificación: npm run typecheck && npm test deben pasar.
Al terminar: commit en TU rama (team/timeout-opcional) con mensaje Conventional Commit en español (estilo del repo), sin push. El repo tiene [decisions]: registra la decisión con 'bond decisions add' y añade los trailers Agent: y Decision: al commit.

[equipo vertical] Trabajas en repos/bond-app, en la rama team/timeout-opcional del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


