---
id: "2026-11-10-bond-app-pat-de-github-fino-por-run-fuera-de-la-imagen"
title: "bond-app: PAT de GitHub fino, por run, fuera de la imagen"
status: "superseded"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "«podemos \"traspasarle el gh_auth\" o hacer el login mas interactivo?» y, preguntado si eso sustituía al PAT fino de D5, eligió «Usar tu sesión de gh», «Ahora, dentro de P3» (usuario, 2026-11-11)"
accepted_via: "user"
supersedes: ""
superseded_by: "2026-11-11-bond-app-el-token-de-github-de-los-runs-sale-de-la-sesion-de-gh-del-usuario"
links:
  - "branch: main"
  - "head: d7ba42d"
---


## Context

El orquestador necesita empujar ramas y abrir PRs en los repos del ticket.

## Decision

Se usa un fine-grained PAT limitado a los repos del ticket, inyectado al crear el run y nunca grabado en la imagen.

## Rejected alternatives

GitHub App (más adecuada si lo usa más gente; ahora sobra).
