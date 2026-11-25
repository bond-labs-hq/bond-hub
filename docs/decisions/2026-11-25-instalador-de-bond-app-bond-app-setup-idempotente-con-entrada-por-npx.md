---
id: "2026-11-25-instalador-de-bond-app-bond-app-setup-idempotente-con-entrada-por-npx"
title: "Instalador de bond-app: bond-app setup idempotente con entrada por npx"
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

bond-app se instala con npm y luego hay que lanzar install, start y open a mano; nada comprueba Docker, herdr-app, hc, bond ni la imagen antes de que falle un run. El repo de bond-app es privado; el paquete de npm, público.

## Decision

Un comando bond-app setup, repetible, que comprueba e instala lo necesario paso a paso (✓/✗ con su arreglo), instala layout/mods/temas, prepara ~/.bond-app, deja el orquestador como servicio y abre herdr-app con el asistente; entrada de una línea: npx -y @jmanuelcorral/bond-app@latest setup. bond-app doctor hace las mismas comprobaciones sin tocar nada; update y uninstall completan el ciclo; el primer bond-app sin setup.json propone el setup.

## Rejected alternatives

Script curl | sh (el repo es privado y no puede servirlo); hook postinstall de npm (sin interacción y desactivado con --ignore-scripts).
