---
id: "2026-12-04-en-el-fork-bond-app-master-es-copia-exacta-de-upstream-y-el-trabajo-va-en-main"
title: "En el fork bond-app, master es copia exacta de upstream y el trabajo va en main"
status: "superseded"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04: «si, me encaja. Documenta todo esto para que no se pierda el contexto» (sobre dejar de seguir a upstream)"
accepted_via: "user"
supersedes: ""
superseded_by: "2026-12-04-bond-app-deja-de-seguir-a-upstream-fork-independiente-con-cherry-pick-opcional-y-version-de-hc-fijada"
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: 522aa76"
---


## Context

El fork de herdr-app necesita traer cambios de upstream con poco esfuerzo; GitHub solo sincroniza con un clic la rama que existe en upstream.

## Decision

En bond-labs-hq/bond-app, master no lleva cambios propios y se sincroniza con gh repo sync o «Sync fork»; el trabajo propio va en main, rama por defecto, y recibe upstream por merge de master. Se descarta la rama upstream del plan inicial. Clon local en ~/gitrepos/bond-app-next.

## Rejected alternatives

Rama upstream aparte y trabajo en master (descartada: no se sincroniza desde GitHub y obliga a un clon local).
