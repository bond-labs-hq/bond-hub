---
id: "2026-11-25-busqueda-de-prs-github-involves-me-u-owner-repo-azure-por-proyecto-o-repo-y-url-pegada"
title: "Búsqueda de PRs: GitHub involves:@me u owner/repo, Azure por proyecto o repo, y URL pegada"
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

El alta necesita encontrar la PR sin conocer su URL.

## Decision

GitHub: search/issues con is:pr is:open involves:@me, o las PRs abiertas de un owner/repo; Azure: PRs activas del proyecto o repo elegido (_apis/git/pullrequests); siempre se puede pegar la URL de una PR o de una rama. La API exacta de Azure se confirma en P1.

## Rejected alternatives

Solo URL pegada (peor experiencia); listar todas las PRs de la org de Azure (lento y sin filtro).
