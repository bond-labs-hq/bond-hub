---
id: "2026-11-24-copilot-con-el-token-de-su-propio-login-aunque-lleve-permiso-repo"
title: "copilot con el token de su propio login aunque lleve permiso repo"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«Login de Copilot igualmente» tras ver que el token trae repo (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-codex-copilot"
  - "decision: 2026-11-24-codex-y-copilot-en-los-runs-con-login-propio-desde-ajustes-tipo-claude"
  - "branch: main"
  - "head: f4b1b98"
---


## Context

El spike mostró que el token del login de Copilot CLI (gho_, app Copilot CLI, sin refresh ni rotación) tiene los permisos repo, codespace, gist, read:org, read:user y write:plugin_gateway_connections. Con los agentes en bypass, cualquier agente del run puede leerlo: equivale a dar acceso a todos los repos del usuario.

## Decision

Se mantiene «Login con Copilot…» (copilot login --device-code en un contenedor efímero, storeTokenPlaintext horneado) y el token se inyecta por stdin en ~/.copilot/config.json (0600) de cada run. Ajustes avisa del alcance del token y de dónde revocarlo (github.com/settings/applications).

## Rejected alternatives

PAT fine-grained con solo «Copilot Requests»: sin acceso a repos, pero el usuario lo crea y renueva a mano. Ofrecer las dos vías: más superficie de UI.
