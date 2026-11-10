---
id: "2026-11-10-bond-app-arranque-manual-boton-auto-despues"
title: "bond-app: arranque manual, botón Auto después"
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

Cada run gasta tokens; el usuario quiere controlar cuándo se gasta.

## Decision

Un run arranca solo al arrastrar el ticket a Running. El botón Auto se añadirá en una fase posterior.
