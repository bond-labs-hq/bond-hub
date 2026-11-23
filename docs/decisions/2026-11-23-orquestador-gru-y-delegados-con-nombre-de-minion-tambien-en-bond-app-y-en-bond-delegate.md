---
id: "2026-11-23-orquestador-gru-y-delegados-con-nombre-de-minion-tambien-en-bond-app-y-en-bond-delegate"
title: "Orquestador gru y delegados con nombre de minion también en bond-app y en bond-delegate"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "Eligió «bond-app + skills (Recomendado)» al preguntarle hasta dónde extender gru/minions (2026-11-23)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-delegates-hc-bond-app.md"
  - "branch: main"
  - "head: 73ddf99"
---


## Context

bond llama gru al orquestador (launch.mts, solo con herdr agent start) y minions a los agentes de bond team (cli/team.mts MINIONS), pero el orquestador de un run de bond-app se llama agent (hc-client startTerminal), bond tui con BOND_APP=1 ya no nombra nada, y las skills bond-delegate nombran por rol (<rol>-<n>) en las dos variantes.

## Decision

La terminal del orquestador de un run de bond-app se llama gru (se sigue aceptando agent como líder en runs antiguos). bond-delegate, en sus dos variantes (hc y clásica), nombra al delegado con el primer minion libre de la lista de bond team (kevin, stuart, bob...; minion-<n> si se agotan) y lleva el rol aparte: etiqueta role=<rol> en hc, título de panel «<minion> · <rol>» en Herdr clásico. El panel Agentes y la cabecera bond-pane muestran esos nombres. Modifica C3 del plan delegates-hc-bond-app: la variante clásica deja de ser byte a byte la anterior.

## Rejected alternatives

Solo bond-app (los delegados seguirían <rol>-<n>); solo la variante hc de la skill (la clásica intacta por C3).
