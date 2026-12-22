---
id: "2026-12-22-tablero-inicial-y-mapa-nativo-de-entregas-en-bond"
title: "Tablero inicial y mapa nativo de entregas en Bond"
status: "accepted"
date: "2026-12-22"
decided_by: "user"
accepted_by: "me parece genial. Haz un plan y ejecutalo"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: 1908f04"
---


## Context

Los agentes y terminales pueden cambiar durante un ticket. La interfaz debe mostrar la relación entre el trabajo de varios repositorios.

## Decision

Abrir en el tablero y ofrecer un mapa contextual con dependencias explícitas entre tickets. Conservar en Bond la ejecución y permitir leer enlaces de Kanvas con confirmación.

## Rejected alternatives

Incrustar todo Kanvas duplicaría la gestión de estados y ejecuciones.
