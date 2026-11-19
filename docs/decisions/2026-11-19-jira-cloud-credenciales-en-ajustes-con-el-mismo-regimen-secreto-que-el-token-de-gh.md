---
id: "2026-11-19-jira-cloud-credenciales-en-ajustes-con-el-mismo-regimen-secreto-que-el-token-de-gh"
title: "Jira Cloud: credenciales en Ajustes con el mismo régimen secreto que el token de gh"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "tus propuestas valen, añade tambien que el titulo \"se genere\" de forma automatica a partir del ticket, pero que sea editable"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-nuevo-ticket.md#p3"
  - "branch: main"
  - "head: 33831cc"
---


## Decision

Jira Cloud con credenciales en Ajustes (URL del sitio, email, API token), guardadas como el token de gh: fichero 0600 en el dataDir, nunca en env ni devueltas por la API (GET solo {configured, site, email}). Búsqueda con JQL assignee = currentUser() AND statusCategory != Done.
