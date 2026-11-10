---
id: "2026-11-10-bond-app-la-api-local-exige-un-token-por-instalacion"
title: "bond-app: la API local exige un token por instalación"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «1. si» (token por instalación en fichero 0600)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: a67b2bd"
---


## Context

La revisión de P1 (H1) encontró la API del orquestador sin autenticación, con CORS abierto a cualquier origen y devolviendo claves SSH y credenciales: cualquier web abierta en el navegador podría leerla o lanzar runs.

## Decision

El orquestador genera un token por instalación en un fichero con permisos 0600 en su directorio de datos y exige 'Authorization: Bearer <token>' en toda la API y el SSE. Sin CORS comodín (solo el origen del tablero de P2), se rechaza un Host que no sea loopback y no se arranca en una interfaz que no sea loopback. El tablero (P2) lee el token del fichero.

## Rejected alternatives

Sin autenticación, confiando en escuchar solo en localhost: descartado (navegador y DNS rebinding). Cookie de sesión: más compleja para un proceso local.
