---
id: "2026-12-04-bond-se-lleva-a-la-organizacion-bond-labs-hq-copiando-los-repos-hasta-el-corte"
title: "bond se lleva a la organización bond-labs-hq copiando los repos hasta el corte"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «bond-orchestrator me parece bien. publico. de momento el upstream. el mover es \"copiar\" hasta que todo este montado […] Haria un bond-docs con la web nueva y la documentacion» y «bond-labs-hq creada» (plan docs/plans/2026-12-04-bond-labs-hq.md)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 39cc082"
---


## Context

bond, bond-app y bond-hub vivían en la cuenta personal jmanuelcorral y la gente los usa. Los nombres bond-labs y bond-hq estaban ocupados en GitHub.

## Decision

La organización es bond-labs-hq. Los repos se copian con historial (ramas y tags, Actions desactivadas al copiar); los de jmanuelcorral siguen siendo los oficiales hasta el corte, en el que se pasan las issues y se archivan con un README de mudanza. bond-app se copia como bond-orchestrator. La web y la documentación nuevas van en bond-labs-hq/bond-docs. Esta decisión sustituye a la de repo privado en la cuenta personal.

## Rejected alternatives

Transferir los repos (redirecciones automáticas, pero cambia de golpe lo que usa la gente y Pages no redirige).
