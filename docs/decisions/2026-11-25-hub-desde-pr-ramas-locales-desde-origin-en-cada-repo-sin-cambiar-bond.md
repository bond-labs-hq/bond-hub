---
id: "2026-11-25-hub-desde-pr-ramas-locales-desde-origin-en-cada-repo-sin-cambiar-bond"
title: "Hub desde PR: ramas locales desde origin en cada repo, sin cambiar bond"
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

bond team en un hub usa la rama local si existe y si no la crea desde la base; no mira origin/<rama>.

## Decision

bond-app clona el hub en la rama de la PR y, en cada repo donde origin/<rama> existe, crea la rama local <rama> desde ella dejando el clon en la base; los repos sin esa rama arrancan de su base. bond no cambia.

## Rejected alternatives

Enseñar a bond team a usar origin/<rama> (cambio y release de bond).
