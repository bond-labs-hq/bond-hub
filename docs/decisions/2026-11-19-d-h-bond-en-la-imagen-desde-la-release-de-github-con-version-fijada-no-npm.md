---
id: "2026-11-19-d-h-bond-en-la-imagen-desde-la-release-de-github-con-version-fijada-no-npm"
title: "D-H: bond en la imagen desde la release de GitHub con versión fijada (no npm)"
status: "superseded"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "usuario, 2026-12-04: «Sí, solo npm/npx (Recomendado)» (la imagen del runner instala bond con npm con versión fijada)"
accepted_via: "user"
supersedes: ""
superseded_by: "2026-12-04-todo-se-instala-con-npm-npx-sin-binarios-de-bond-instaladores-curl-homebrew-ni-aur"
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md#p4"
  - "branch: main"
  - "head: a37480f"
---


## Context

Para hornear bond en la imagen del runner hay que elegir la fuente: el paquete `bond` de npm es otro proyecto (0.1.5); el nuestro no está publicado en npm, se distribuye por releases de github.com/jmanuelcorral/bond y tap de Homebrew.

## Decision

`setup.sh --with-bond` descarga la release fijada de GitHub (checksum verificado) y la instala en la imagen; la versión vive en `runner/versions.env` (`BOND_VERSION`). Si el Node de la base no cumple el mínimo de bond (≥ 22.18), se sube el pin de la base.
</parameter>
<= null>
