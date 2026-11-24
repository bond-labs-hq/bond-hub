---
id: "2026-11-23-claude-code-en-los-runs-de-bond-app-con-login-oauth-propio-tipo-agy"
title: "Claude Code en los runs de bond-app con login OAuth propio, tipo agy"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«si, conviértelo en un plan por fases, y empecemos con la primera» (2026-11-23)"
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

La imagen del runner ya instala claude por npm, pero el orquestador inyecta su credencial en ~/.claude/config.json (Claude Code usa ~/.claude/.credentials.json) y no hay forma de iniciar sesión desde Ajustes. Comprobado: claude auth login imprime la URL de OAuth y lee el código por stdin; claude auth status da loggedIn y loginExpiresAt; con hasCompletedOnboarding y la confianza en ~/.claude.json más theme/skipDangerousModePermissionPrompt en settings.json el primer arranque no pregunta nada.

## Decision

Claude se integra como agy: login desde Ajustes en un contenedor efímero con claude auth login (código por stdin, sin tmux), custodia de ~/.claude/.credentials.json con 0600 en el directorio de datos, inyección por stdin en cada run, run bloqueado sin sesión o con «Not logged in», resincronización del fichero al terminar y aviso de caducidad (loginExpiresAt). La imagen hornea onboarding, confianza de /workspace, bypass y DISABLE_AUTOUPDATER. Antes de construir, un spike con un login real valida que la copia del fichero funcione en otros contenedores y en paralelo; si falla, se replantea con claude setup-token y una decisión aparte sobre D7.

## Rejected alternatives

claude setup-token + CLAUDE_CODE_OAUTH_TOKEN: un año y solo inferencia, pero en variable de entorno (choca con D7). Pilotar el TUI con tmux como agy: innecesario, auth login lee stdin.
