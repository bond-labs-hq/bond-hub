---
id: "2026-12-04-bond-app-sale-de-la-red-de-forks-de-herdr-despues-de-fusionar-las-pr-abiertas"
title: "bond-app sale de la red de forks de herdr, después de fusionar las PR abiertas"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «decisiones: 1 sacamos de la red de forks, 2. SI deberia de arrancar y vigilar el orquestador. No va a haber firmas»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 494eb76"
---


## Context

bond-labs-hq/bond-app es un fork de GitHub de herdrdev/herdr-app y ya no sigue a upstream. Como fork, gh pr create apunta por defecto a herdrdev y el repo aparece en la red de herdr. GitHub ofrece Settings → Danger Zone → Leave fork network para forks públicos de menos de 1 GB y sin forks hijos; es permanente y, según su documentación, el repo no conserva issues, PR ni estrellas.

## Decision

Se saca bond-labs-hq/bond-app de la red de forks con Leave fork network (lo hace un admin desde la web). Primero se fusionan las PR abiertas del fork (#1–#5) en main, para no perderlas; después se sale de la red. El remoto upstream local sigue sirviendo para cherry-pick.

## Rejected alternatives

Quedarse en la red (descartado por el usuario). Recrear el repo sin fork (descartado: pierde PR y configuración igual y es más trabajo).
