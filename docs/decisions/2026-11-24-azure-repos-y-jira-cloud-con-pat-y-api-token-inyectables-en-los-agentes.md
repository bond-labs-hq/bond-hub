---
id: "2026-11-24-azure-repos-y-jira-cloud-con-pat-y-api-token-inyectables-en-los-agentes"
title: "Azure Repos y Jira Cloud con PAT y API token, inyectables en los agentes"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«Solo Azure Repos», «Issues como historia», «API token en vez de OAuth», «PAT en vez de OAuth», «Quiero que el API Token de Jira se pueda inyectar en el contenedor… El PAT de AzureDevOps igual», «guarda y empieza P1» (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-azure-jira"
  - "branch: main"
  - "head: 6acec07"
---


## Context

bond-app solo integra GitHub. El usuario trabaja también con Azure DevOps y Jira, y usa MCP de Jira y skills que revisan PR de Azure DevOps desde los agentes.

## Decision

Azure DevOps entra solo como host de repos (Azure Repos: clon, push, PR, ramas) con un PAT; Jira Cloud solo como historia del ticket (buscar y enlazar issues) con email y API token. Sin OAuth. Las dos credenciales se custodian en el orquestador y, con el interruptor «Disponible para los agentes» (activado por defecto), llegan por stdin a ficheros 0600 del run y como variables de entorno a los agentes y sus hijos (JIRA_URL, JIRA_USERNAME, JIRA_API_TOKEN; AZURE_DEVOPS_ORG_URL, AZURE_DEVOPS_PAT, AZURE_DEVOPS_EXT_PAT), nunca por docker -e. Fuera: Azure Boards, transiciones o comentarios en Jira, hubs con Azure.

## Rejected alternatives

OAuth (3LO de Atlassian, Entra para Azure): exige registrar apps y gestionar refresh tokens. Work items de Azure Boards: no hacen falta. No inyectar las credenciales: el MCP de Jira y las skills de PR no funcionarían.
