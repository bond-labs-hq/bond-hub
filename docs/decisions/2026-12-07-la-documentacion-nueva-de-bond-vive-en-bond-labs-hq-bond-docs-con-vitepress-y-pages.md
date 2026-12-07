---
id: "2026-12-07-la-documentacion-nueva-de-bond-vive-en-bond-labs-hq-bond-docs-con-vitepress-y-pages"
title: "La documentación nueva de bond vive en bond-labs-hq/bond-docs con VitePress y Pages"
status: "accepted"
date: "2026-12-07"
decided_by: "agent:pi/gru"
accepted_by: "«si puedes crear repos usando mi token. Crea el REPO (bond-docs) y nos ponemos en marcha con el plan.» y, al aprobar el plan (que incluía el stack VitePress+Pages), «si, creo que lo mejor es centrar el contenido sobre Bond-orchestrator.» (usuario, 2026-12-07)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-07-bond-docs.md"
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md#A4"
  - "branch: feat/ticket-75a6ffaa"
  - "head: a1ab000"
---


## Context

La documentación pública de bond vivía en el propio repo jmanuelcorral/bond (docs/ + site/ con VitePress, publicada en josecorral.dev/bond). El producto ha cambiado y el plan bond-labs-hq (fase A4) preveía un repo de docs nuevo en la organización. El usuario pidió crearlo y ponerlo en marcha.

## Decision

La web y la documentación nuevas viven en el repo bond-labs-hq/bond-docs (público, creado el 2026-12-07), con el mismo stack que el sitio viejo: Markdown en docs/ + VitePress, GitHub Pages de la organización, build en PR y deploy en main. Sustituirá a josecorral.dev/bond tras el corte.

## Rejected alternatives

Seguir documentando en el repo jmanuelcorral/bond (descartado: el producto vive ya en la organización y ese repo está marcado como mudado); esperar al corte para crear el repo (descartado: el usuario quiere empezar ya).
