---
id: "2026-11-23-d-cc-skills-de-delegacion-por-variante-segun-bond-app-en-build"
title: "D-CC: skills de delegación por variante según BOND_APP en build"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "«si, dale caña» (usuario, 2026-11-23, aprobando el plan delegates-hc-bond-app que la contiene)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-delegates-hc-bond-app.md#p2"
  - "branch: main"
  - "head: 41af854"
---


## Decision

Las skills de delegación (bond-delegate, bond-team) se instalan en dos variantes elegidas por la presencia de BOND_APP durante el setup: dentro de la imagen del runner, la variante hc; en el host, la clásica herdr. Sin condicionales en tiempo de uso.
