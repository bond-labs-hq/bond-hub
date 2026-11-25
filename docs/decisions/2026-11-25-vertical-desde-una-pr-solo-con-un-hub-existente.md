---
id: "2026-11-25-vertical-desde-una-pr-solo-con-un-hub-existente"
title: "Vertical desde una PR: solo con un hub existente"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "Solo con un hub existente — respuesta del usuario, 2026-11-25"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-ticket-desde-pr.md"
  - "branch: main"
  - "head: accb550"
---


## Context

En la organización de Azure los verticales son la misma rama con PR en varios repos (feature/NAV-4348 en 9), y no siempre pasan por un hub (ismHUB lista 4 repos y no tiene esas ramas).

## Decision

Un ticket desde una PR monta un hub existente: si la PR es del hub, el hub en esa rama; si es de un repo de un hub, el usuario elige ese hub en el alta. Del hub entran los repos que tengan la rama en remoto (en ella) y el resto en su base; las PRs asociadas son las de esa rama en los repos del hub. Repos con PR en la misma rama que no están en el hub no entran. Sin hub, el ticket es de un solo repo.

## Rejected alternatives

Montar todas las PRs hermanas de la organización con la misma rama, creando un hub al vuelo (modo lista de repos); solo la PR elegida, sin hermanas.
