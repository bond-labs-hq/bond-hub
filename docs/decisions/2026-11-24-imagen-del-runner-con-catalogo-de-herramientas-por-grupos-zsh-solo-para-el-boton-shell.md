---
id: "2026-11-24-imagen-del-runner-con-catalogo-de-herramientas-por-grupos-zsh-solo-para-el-boton-shell"
title: "Imagen del runner con catálogo de herramientas por grupos; zsh solo para el botón Shell"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "modal, fusiona el asistente, catálogo por defecto y zsh solo shell (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-ajustes-imagen"
  - "branch: main"
  - "head: f4b1b98"
---


## Context

La imagen del runner es node:22-bookworm-slim con git, curl y procps: sin ripgrep, jq, python ni compilador. El usuario quiere poder personalizarla con utilidades de developer (zsh, oh-my-zsh...).

## Decision

setup.sh acepta --tools con grupos de un catálogo (esenciales, busqueda, shell, python, go, rust, java, dotnet, js, db, cloud) más paquetes apt extra validados. Por defecto: esenciales, busqueda y shell. Lo que no viene de apt lleva versión y sha256 fijados en versions.env. La selección se guarda en el orquestador, viaja al rebuild y el manifiesto registra lo construido para detectar desfase. zsh con oh-my-zsh es solo para el botón Shell (docker exec ... zsh); los agentes siguen con bash como SHELL.

## Rejected alternatives

zsh como shell de los agentes: claude copia la config de la shell del usuario para sus comandos y oh-my-zsh los haría más lentos e impredecibles. Lista libre de paquetes sin catálogo: sin versiones fijadas ni estimación de tamaño.
