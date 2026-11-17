---
id: "2026-11-17-bond-app-reintentos-de-push-y-pr-3-espera-creciente-y-blocked-al-agotarlos"
title: "bond-app: reintentos de push y PR (3, espera creciente) y blocked al agotarlos"
status: "accepted"
date: "2026-11-17"
decided_by: "agent:claude/reviewer-1"
accepted_by: "si, guárdalo y lanza P1"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "docs/plans/2026-11-17-bond-app-deuda.md"
  - "branch: main"
  - "head: b46356d"
---


## Context

Deuda de P4 (MEDIUM-3): un fallo transitorio de push o PR bloquea el run al primer intento.

## Decision

Push y PR reintentan hasta 3 veces con espera creciente; agotados, el run pasa a blocked con el motivo; un PR ya abierto para la rama se enlaza al run.

## Rejected alternatives

Sin reintentos (actual); reintentos ilimitados hasta el timeout del ticket.
