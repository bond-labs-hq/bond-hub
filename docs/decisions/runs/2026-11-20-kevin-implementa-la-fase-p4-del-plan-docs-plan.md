---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-modelo-defecto-y-borrado-p4"
base: "main@de3ad20"
orchestrator: "pi"
started_at: "2026-11-20T12:52:29Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-11-20T12:52:29Z**

Implementa la fase P4 del plan docs/plans/2026-11-20-bond-app-modelo-defecto-y-borrado.md del hub (sección «P4: Bondificación automática de repos en el run (D-U)», rama nueva = esta) con la skill plan-execute. Claves del contrato: (1) Ticket gana campo 'bondify: boolean' con defecto true cuando el cliente no lo manda; POST /tickets lo acepta y se devuelve en el ticket; validations y tipos actualizados. (2) Dialogo 'Nuevo ticket' de bond-board: checkbox 'Bondificar el repo si no lo esta' marcado por defecto junto al de llevar el cuerpo del issue, y manda bondify en el create. (3) En src/core/orchestrator.ts, nuevo paso en el arranque del run entre la preparacion del repo (clone + rama) y startTerminal/resolveAgentCommand: si config.runnerLauncher==='bond' y ticket.bondify !== false, exec en el contenedor: si NO existe /workspace/repo/.bond/bond.toml y existe 'bond' en PATH, ejecutar en /workspace/repo 'bond init --yes --agents <ticket.agent>' (bond setup de usuario ya esta hecho en la imagen), luego 'git add -A' y commit con 'git -c user.name=bond-app -c user.email=bond-app@localhost commit -m chore: bond init'; registra un evento del run con lo hecho. (4) Si el repo ya tiene .bond/bond.toml no tocar nada; si bond init o el commit fallan, log/evento y continuar sin lanzar error (el probe actual de resolveAgentCommand decide el fallback pelado como hoy); con bondify=false no ejecutar ni el sondeo. (5) Verificar en vivo que pi carga las Bond Extensions tras bondificar (confianza de proyecto de pi no interactiva): en el README o comentario deja constancia de como se garantiza; si bond tui ya la concede, no hace falta nada extra. (6) Tests unit: bondify default true y false explícito en POST /tickets; bondifyRepo con dockerClient simulado (ya bondificado, bond ausente, init fail, bondify false); UI test del checkbox. Deben pasar npm test, npm run test:ui y herdr-app check app/mods/bond-board. Commit unico git-conventional-commit con trailer Agent: agy/kevin. Verificacion local completa antes de reportar; la e2e con repo sandbox sin bond la hago yo. Informe con SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-modelo-defecto-y-borrado-p4 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


