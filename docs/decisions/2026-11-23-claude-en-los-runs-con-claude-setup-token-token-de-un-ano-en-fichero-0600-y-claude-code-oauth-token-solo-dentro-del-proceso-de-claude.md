---
id: "2026-11-23-claude-en-los-runs-con-claude-setup-token-token-de-un-ano-en-fichero-0600-y-claude-code-oauth-token-solo-dentro-del-proceso-de-claude"
title: "Claude en los runs con claude setup-token: token de un año en fichero 0600 y CLAUDE_CODE_OAUTH_TOKEN solo dentro del proceso de claude"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«haz la prueba con setup-token. Si funciona lo adoptamos» (2026-11-23); la prueba funcionó"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-23-bond-app-claude-agente.md"
  - "phase: P1"
  - "branch: main"
  - "head: cebe0ee"
---


## Context

El spike P1 del plan bond-app-claude-agente demostró que los refreshToken de una sesión de claude auth login rotan y son de un solo uso: copiar la sesión a cada run se rompe en la primera renovación (≤ 8 h). Con claude setup-token (mismo flujo de URL y código, solo user:inference) el token dura un año y no se renueva; probado en dos contenedores en paralelo, con -p y en sesión interactiva con --dangerously-skip-permissions, sin crear ni reescribir ficheros.

## Decision

Claude se autentica en los runs con un token de claude setup-token obtenido desde Ajustes (contenedor efímero, TUI pilotado como agy), custodiado con 0600 en el directorio de datos e inyectado por stdin en ~/.claude/oauth-token (0600, runner). Un envoltorio de la imagen (claude en el PATH antes que el binario real) lee ese fichero y arranca claude con CLAUDE_CODE_OAUTH_TOKEN solo en ese proceso: nunca docker -e, argumentos ni la imagen. Esto matiza D7: la variable existe solo dentro del contenedor, en el proceso del agente y sus hijos, con la misma exposición que el propio fichero. Sin resincronización: el token no cambia. Se revoca en claude.ai/settings/claude-code.

## Rejected alternatives

Copiar ~/.claude/.credentials.json de claude auth login (modelo agy): roto por la rotación de refreshToken entre runs. Renovador central en el orquestador: depende de comportamiento no documentado y es complejo. Login por run: mala experiencia.
