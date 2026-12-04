---
id: "2026-12-04-todo-se-instala-con-npm-npx-sin-binarios-de-bond-instaladores-curl-homebrew-ni-aur"
title: "Todo se instala con npm/npx: sin binarios de bond, instaladores curl, Homebrew ni AUR"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04, en A3: «@bond-labs-hq/bond (Recomendado)», sobre Homebrew y AUR «no los usaremos. se instalara todo por npx» y, sobre los binarios, «Sí, solo npm/npx (Recomendado)»"
accepted_via: "user"
supersedes: "2026-11-19-d-h-bond-en-la-imagen-desde-la-release-de-github-con-version-fijada-no-npm"
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: b31c1ab"
---


## Context

bond se distribuía como paquete npm (@jmanuelcorral/bond), como binario independiente en releases de GitHub con instaladores curl (install.sh/install.ps1) y autoactualización, como fórmula de Homebrew (jmanuelcorral/tap) y como paquete de AUR; la imagen del runner bajaba el binario de la release (D-H). Con la mudanza a bond-labs-hq hay que decidir qué canales se mantienen.

## Decision

En la organización bond-labs-hq todo se instala con npm/npx: el punto de entrada es npx -y @bond-labs-hq/bond-orchestrator@latest setup, que deja bond, hc y Bond. bond se publica solo en npm como @bond-labs-hq/bond y se actualiza con npm. Se quitan los binarios independientes de bond, install.sh/install.ps1 con curl, su autoactualización, la fórmula de Homebrew, el paquete de AUR y sus workflows. La imagen del runner instala @bond-labs-hq/bond@<versión fijada> con npm. Bond (la app de escritorio) se sigue publicando en sus releases de GitHub, porque no es un paquete npm; la instala el setup del orquestador. Sustituye a D-H.

## Rejected alternatives

Mantener los binarios y los instaladores curl y quitar solo Homebrew y AUR (descartado por el usuario). Mantener el scope @jmanuelcorral/bond (descartado: mismo scope que el orquestador).

## Consequences

Antes del corte hay que crear la organización bond-labs-hq en npmjs con trusted publishing para bond y bond-orchestrator, y deprecar @jmanuelcorral/bond y @jmanuelcorral/bond-app apuntando a los nuevos. Quien instaló el binario o la fórmula tendrá que pasarse a npm en el corte.
