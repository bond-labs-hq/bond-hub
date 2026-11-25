---
id: "2026-11-25-el-ticket-guarda-la-pr-de-origen-en-source-pr-url-con-id-host-repo-pr-n"
title: "El ticket guarda la PR de origen en source_pr_url con id host-repo-pr-n"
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

Un ticket desde PR necesita recordar su PR y tener un id estable como los de issues.

## Decision

Columna opcional tickets.source_pr_url; target_branch es la rama de la PR y base_branch su destino; id <host>-<repo>-pr-<n> (gh-bond-app-pr-42, az-api-pr-17) o ticket-<uuid8> para una rama sin PR; un segundo ticket para la misma PR se rechaza.

## Rejected alternatives

Reutilizar issue_url para la PR (mezcla issue e historia con PR); id ticket-<uuid8> siempre (sin deduplicar).
