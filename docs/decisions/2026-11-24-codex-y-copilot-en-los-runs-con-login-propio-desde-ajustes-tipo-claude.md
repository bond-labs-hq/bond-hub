---
id: "2026-11-24-codex-y-copilot-en-los-runs-con-login-propio-desde-ajustes-tipo-claude"
title: "codex y copilot en los runs con login propio desde Ajustes, tipo claude"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "codex: «Cuenta de ChatGPT»; copilot: «Login propio de Copilot» (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-codex-copilot"
  - "branch: main"
  - "head: f4b1b98"
---


## Context

codex y copilot están en la imagen pero sin credencial ni arranque desatendido. Dentro de los runs gh no tiene sesión: el token de GitHub solo sirve para clonar, y dárselo a copilot daría al agente acceso a todos los repos del usuario.

## Decision

codex se autentica con la cuenta de ChatGPT del usuario: «Login con ChatGPT…» en Ajustes con codex login --device-auth en un contenedor efímero; la sesión se custodia y llega a cada run por stdin. copilot usa su propio login: «Login con Copilot…» con copilot login (device code) en un contenedor efímero; el token es de la app Copilot CLI, no la sesión de gh. Ambos arrancan sin preguntas (codex --dangerously-bypass-approvals-and-sandbox, copilot --yolo) y bloquean el run sin sesión. Antes, un spike comprueba si sus tokens rotan al renovarse.

## Rejected alternatives

Clave de API de OpenAI para codex: estable, pero pago por uso. PAT fine-grained con «Copilot Requests»: mínimo alcance pero lo gestiona el usuario a mano. Reutilizar el token de gh para copilot: el agente tendría acceso a todo GitHub.
