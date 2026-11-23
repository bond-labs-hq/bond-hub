---
id: "2026-11-23-d-df-solo-programas-de-agente-de-codigo-cuentan-como-agentes-en-el-panel"
title: "D-DF: solo programas de agente de código cuentan como agentes en el panel"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "\"estamos contando un dev-server (que un agente lanza para que probemos cosas) como agente en el panel de agentes\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-agentes-modos-view.md#p2"
  - "branch: main"
  - "head: cb763bd"
---


## Decision

El panel Agentes de bond-app solo considera agentes los terminales hc cuyo programa detectado es un agente de código conocido (bond, pi, antigravity, claude, codex, copilot, opencode, gemini…); npm/node/zsh/bash son procesos auxiliares: sin fila, sin contar en «N activos», sin bloque en PANELES. La terminal bond del orquestador sí es agente.
