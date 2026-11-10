---
id: "2026-11-10-bond-app-el-orquestador-sirve-el-tablero-en-su-mismo-origen"
title: "bond-app: el orquestador sirve el tablero en su mismo origen"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «Lo sirve el orquestador»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: 2450e98"
---


## Context

P2 necesita un tablero web y, con D13, el navegador debe obtener el token de la API sin exponerlo a otras webs.

## Decision

El tablero es HTML/TypeScript sin framework ni build pesado, servido por el propio orquestador en su mismo origen localhost. Sin CORS para el tablero; el orquestador entrega el token solo a su propia página (mismo origen, con la comprobación de Host de D13), nunca por una ruta legible desde otro origen.

## Rejected alternatives

App aparte con Vite y React en su propio origen: descartada (dependencias, build y el problema de llevar el token al navegador).
