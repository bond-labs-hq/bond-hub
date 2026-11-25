---
id: "2026-11-25-un-ticket-desde-pr-trabaja-en-la-rama-de-la-pr-y-la-actualiza-con-push"
title: "Un ticket desde PR trabaja en la rama de la PR y la actualiza con push"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "Trabaja en la rama (Recomendado) — respuesta del usuario, 2026-11-25"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-ticket-desde-pr.md"
  - "branch: main"
  - "head: accb550"
---


## Context

En «Nuevo ticket» se puede partir de una PR o rama remota de GitHub o Azure DevOps. Había que decidir si el agente continúa el trabajo o solo revisa.

## Decision

El run hace checkout de la rama de la PR, el agente trabaja sobre ella y la entrega hace push a esa misma rama; la PR existente se actualiza y se enlaza en el run. Las PRs de forks no se pueden elegir.

## Rejected alternatives

Solo revisar y comentar sin push; elegir entre continuar o revisar al crear (dos entregas distintas).
