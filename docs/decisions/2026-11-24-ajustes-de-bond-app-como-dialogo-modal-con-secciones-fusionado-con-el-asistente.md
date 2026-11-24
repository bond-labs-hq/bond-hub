---
id: "2026-11-24-ajustes-de-bond-app-como-dialogo-modal-con-secciones-fusionado-con-el-asistente"
title: "Ajustes de bond-app como diálogo modal con secciones, fusionado con el asistente"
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

Ajustes es un panel lateral de 320 px con jerga interna, textos largos, los 7 agentes aunque no se usen y estados contradictorios; el asistente de primer arranque repite parte de lo mismo en otra interfaz.

## Decision

Ajustes se abre desde la barra de título como diálogo modal (unos 760x560) con navegación lateral: Orquestador, Agentes, GitHub, Imagen y Avanzado, con indicadores de pendiente. El bloque settings sale del layout. El asistente de primer arranque reutiliza esas mismas secciones en modo paso a paso; no hay dos interfaces.

## Rejected alternatives

Vista a pantalla completa del tablero: más sitio pero saca al usuario del trabajo para algo ocasional. Mantener el asistente aparte: dos interfaces que mantener y que divergen.
