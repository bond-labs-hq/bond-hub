---
id: "2026-11-19-wizard-en-bond-settings-con-estado-setup-en-el-orquestador-y-setup-done-de-una-sola-vez"
title: "Wizard en bond-settings con estado /setup en el orquestador y setup_done de una sola vez"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"collons, vamos con el wizard y lo validamos todo\" (sobre el borrador v2 presentado)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-wizard-configuracion.md"
  - "branch: main"
  - "head: 3a34087"
---


## Decision

El asistente de primera configuración vive en el mod bond-settings (vista wizard, 4 pasos: elegir agentes → credenciales por agente → GitHub → imagen/rebuild + Finalizar). Se lanza automáticamente al cargar el tablero si GET /setup dice !complete && !setup_done; tras finalizar, la marca setup_done lo calla para siempre; Ajustes muestra la configuración editable y un botón «Reabrir asistente». El estado (selección de agentes, setup_done) se guarda en la DB del orquestador vía nuevos endpoints GET/PUT /api/v1/setup.
