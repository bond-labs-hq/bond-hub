---
id: "2026-11-10-bond-app-pat-de-github-fino-por-run-fuera-de-la-imagen"
title: "bond-app: PAT de GitHub fino, por run, fuera de la imagen"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "Usuario, 2026-11-10, al aprobar el plan bond-app: \"si, apruebo, arrancamos\" (plan docs/plans/2026-11-10-bond-app.md)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: d7ba42d"
---


## Context

El orquestador necesita empujar ramas y abrir PRs en los repos del ticket.

## Decision

Se usa un fine-grained PAT limitado a los repos del ticket, inyectado al crear el run y nunca grabado en la imagen.

## Rejected alternatives

GitHub App (más adecuada si lo usa más gente; ahora sobra).
