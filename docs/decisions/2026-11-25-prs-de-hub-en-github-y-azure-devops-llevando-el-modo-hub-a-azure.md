---
id: "2026-11-25-prs-de-hub-en-github-y-azure-devops-llevando-el-modo-hub-a-azure"
title: "PRs de hub en GitHub y Azure DevOps, llevando el modo hub a Azure"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "Sí, GitHub y Azure — respuesta del usuario, 2026-11-25"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-ticket-desde-pr.md"
  - "branch: main"
  - "head: accb550"
---


## Context

El modo hub de bond-app solo funciona con GitHub (detección, montaje de repos y entrega).

## Decision

Los tickets desde la PR de un hub se soportan en GitHub y Azure DevOps; el modo hub se extiende a Azure (detectar hub.toml, montar repos con el PAT por stdin, entregar PRs de Azure).

## Rejected alternatives

Solo GitHub para hubs en esta feature, dejando Azure-hub para otro plan.
