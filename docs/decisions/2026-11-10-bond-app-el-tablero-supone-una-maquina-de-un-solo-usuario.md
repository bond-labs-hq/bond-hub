---
id: "2026-11-10-bond-app-el-tablero-supone-una-maquina-de-un-solo-usuario"
title: "bond-app: el tablero supone una máquina de un solo usuario"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «Aceptar: máquina de un solo usuario»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: a0f132e"
---


## Context

La revisión de P2 (M1) vio que la página del tablero, servida en GET / sin autenticación, lleva el token de la API: cualquier proceso o cuenta de la máquina puede leerlo con curl, y el fichero 0600 de D13 solo protegía frente a otras cuentas.

## Decision

Se acepta: bond-app supone un equipo personal de un solo usuario. Cualquier proceso del usuario ya puede leer el fichero 0600 del token, así que servirlo en la página del mismo origen no empeora ese caso. La suposición se documenta en el README y en AGENTS.md de bond-app. Si un día se usa en máquinas compartidas, se cambia por un código de arranque de un solo uso y una cookie HttpOnly de sesión.

## Rejected alternatives

Código de arranque de un solo uso y cookie HttpOnly ya en P2: descartado por ahora por el usuario.
