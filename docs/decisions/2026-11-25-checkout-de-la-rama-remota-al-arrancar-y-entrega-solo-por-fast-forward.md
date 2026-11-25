---
id: "2026-11-25-checkout-de-la-rama-remota-al-arrancar-y-entrega-solo-por-fast-forward"
title: "Checkout de la rama remota al arrancar y entrega solo por fast-forward"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "me parece bien vamos! (usuario, 2026-11-25, aprobando el plan bond-app-ticket-desde-pr)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-ticket-desde-pr.md"
  - "branch: main"
  - "head: accb550"
---


## Context

Hoy el run siempre crea feat/<id> desde la base y el push no mira la rama destino remota.

## Decision

Con PR o rama de origen, el run hace checkout -B <rama> origin/<rama>; antes de entregar PUSH_SCRIPT hace fetch de origin/<rama> y exige fast-forward; si la rama remota avanzó, la entrega falla con mensaje claro y nunca fuerza.

## Rejected alternatives

Push con --force-with-lease (podría pisar trabajo ajeno en la PR); rebase automático sobre la rama remota (conflictos sin revisión).
