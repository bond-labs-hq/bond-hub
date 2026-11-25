---
id: "2026-11-25-plataformas-del-instalador-linux-macos-apple-silicon-y-windows"
title: "Plataformas del instalador: Linux, macOS Apple Silicon y Windows"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "sí, inclúyelo; acepto tus recomendaciones y guarda el plan (usuario, 2026-11-25, plan bond-app-instalador)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-instalador.md"
  - "branch: main"
  - "head: accb550"
---


## Context

herdr-app, hc y herdr publican binarios windows-x86_64; herdr-app no publica macos-x86_64; bond CLI se prueba en Windows.

## Decision

Linux x86_64/aarch64 y macOS Apple Silicon primero; Windows x86_64 nativo con Docker Desktop (WSL2) en una fase propia (rutas de herdr-app, permisos con ACL, acceso directo y tarea programada, CI en Windows), con la validación de extremo a extremo pendiente de una máquina Windows. Mac Intel fuera mientras herdr-app no lo publique.

## Rejected alternatives

Dejar Windows fuera; Windows solo vía WSL2.
