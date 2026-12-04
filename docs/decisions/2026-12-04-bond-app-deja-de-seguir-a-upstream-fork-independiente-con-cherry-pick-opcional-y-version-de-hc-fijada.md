---
id: "2026-12-04-bond-app-deja-de-seguir-a-upstream-fork-independiente-con-cherry-pick-opcional-y-version-de-hc-fijada"
title: "bond-app deja de seguir a upstream: fork independiente con cherry-pick opcional y versión de hc fijada"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «vamos a dejar de ser compatibles con upstream […] la idea es que el fork sirva de base» y, tras la propuesta, «si, me encaja. Documenta todo esto para que no se pierda el contexto»"
accepted_via: "user"
supersedes: "2026-12-04-en-el-fork-bond-app-master-es-copia-exacta-de-upstream-y-el-trabajo-va-en-main"
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 1a3019c"
---


## Context

Mantener el fork compatible con herdrdev/herdr-app obligaba a merges continuos: upstream hizo 457 commits en 30 días (297 arreglos, releases semanales) y tocó 708 ficheros, 71 de ellos ya cambiados por nosotros; el renombrado de textos en 88 ficheros hace que casi cualquier arreglo choque. Además, el fork va a ser la base de Bond, no una variante de Herdr. herdr-core (hc) sigue siendo de upstream y la app habla con él por un protocolo versionado (GENERATION = 1 en src/hc.rs) y hoy actualiza el core sola desde releases.herdr.dev.

## Decision

bond-labs-hq/bond-app es un fork independiente: no se hacen merges de upstream. Se conserva el remoto upstream solo para traer arreglos concretos con cherry-pick cuando compense (seguridad, plataforma, protocolo del core). Se pueden renombrar los nombres internos (HERDR_* → BOND_*, el módulo de mods "herdr" → "bond", el crate herdr-shell, el contexto de teclado) y borrar lo de upstream que Bond no usa (mods genéricos, welcome, fixtures main/terminals, telemetría y feedback por HTTP, scripts de notas). main es la única rama; master desaparece. herdr-core sigue siendo upstream con versión fijada: la app no actualiza el core sola y la versión de hc se fija y se sube a mano, tras probarla, en la app, sus instaladores, el orquestador y la imagen del runner.

## Rejected alternatives

Seguir a upstream con merges (descartado: trabajo semanal y conflictos crecientes). Cortar del todo sin remoto upstream (descartado: se pierde el acceso fácil a arreglos de plataforma y seguridad). Forkear también herdr-core (descartado por ahora: es otro proyecto; se fija versión en su lugar).

## Consequences

Los arreglos de la app (unos 300 al mes en upstream) pasan a ser nuestros salvo cherry-pick; también vendor/ (gpui, zed) y ghostty. Un core de generación nueva no llega solo: subirlo es una tarea explícita. Queda por decidir si se saca el repo de la red de forks de herdr en GitHub.
