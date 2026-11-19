---
id: "2026-11-19-wizard-limitado-a-los-cinco-agentes-del-script-login-por-tab-de-herdr-pegado-de-config"
title: "Wizard limitado a los cinco agentes del script; login por tab de herdr + pegado de config"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"collons, vamos con el wizard y lo validamos todo\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-wizard-configuracion.md"
  - "branch: main"
  - "head: 3a34087"
---


## Decision

El wizard ofrece los cinco agentes que soporta runner/setup.sh (pi, claude, codex, copilot, agy). El login de cada agente reutiliza el patrón de gh: abrir el CLI en un tab de herdr cuando exista, y captura/pegado de la config en el diálogo de credencial existente; sin lectura automática del home del usuario por defecto. Azure DevOps y Jira no entran en el wizard de este plan.
