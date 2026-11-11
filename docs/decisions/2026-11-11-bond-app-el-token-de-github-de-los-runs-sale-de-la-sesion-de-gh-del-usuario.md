---
id: "2026-11-11-bond-app-el-token-de-github-de-los-runs-sale-de-la-sesion-de-gh-del-usuario"
title: "bond-app: el token de GitHub de los runs sale de la sesión de gh del usuario"
status: "accepted"
date: "2026-11-11"
decided_by: "agent:claude/reviewer-1"
accepted_by: "«podemos \\\"traspasarle el gh_auth\\\" o hacer el login mas interactivo?» y, preguntado si eso sustituía al PAT fino de D5, eligió «Usar tu sesión de gh», «Ahora, dentro de P3» (usuario, 2026-11-11)"
accepted_via: "user"
supersedes: "2026-11-10-bond-app-pat-de-github-fino-por-run-fuera-de-la-imagen"
superseded_by: ""
links:
  - "docs/plans/2026-11-10-bond-app.md"
  - "branch: main"
  - "head: 8c8bb84"
---


## Context

Lanzar un run pedía pegar un token de GitHub cada vez. D5 pedía un PAT fino limitado a los repos del ticket; el usuario prefiere no gestionarlo y usar su sesión de gh (permisos repo y workflow sobre todos sus repos).

## Decision

En Ajustes de herdr-app, «Usar mi sesión de gh» lee `gh auth token` del host y el orquestador lo guarda como credencial de GitHub (fichero 0600, igual que las credenciales de agentes, nunca en la imagen). Si no hay sesión, «Iniciar sesión» abre una terminal con `gh auth login --web`. Lanzar un run usa esa credencial sin pedir nada; sigue llegando al contenedor por stdin (D8). Se puede sustituir o borrar desde Ajustes.

## Rejected alternatives

PAT fino por repo guardado una vez (D5): descartado por el usuario por el paso manual. Ofrecer ambas opciones: descartado.

## Consequences

Sustituye a D5. El agente de cada run tiene acceso a todos los repos de la cuenta: el criterio 2 de P4 pasa de «el PAT solo puede escribir en los repos del ticket» a «el run solo empuja la rama del ticket a los repos del ticket», comprobado por el orquestador, no por el token. Si el token de gh caduca o se revoca, Ajustes lo dice y se renueva igual.
