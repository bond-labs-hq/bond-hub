---
id: "2026-11-25-prs-asociadas-de-un-hub-misma-rama-como-head-en-cada-repo"
title: "PRs asociadas de un hub: misma rama como head en cada repo"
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

Las PRs de un hub hoy solo se enlazan por una línea con nombres de repos en el cuerpo.

## Decision

Las PRs asociadas son las abiertas con la misma rama como head en cada repo del hub (GitHub pulls?head=, Azure searchCriteria.sourceRefName); se enseñan en el alta, se guardan en repo_states del run, la entrega las actualiza y abre las que falten, y los cuerpos enlazan las URLs hermanas.

## Rejected alternatives

Leer enlaces de PR del cuerpo de la PR del hub (frágil, depende de texto libre).
