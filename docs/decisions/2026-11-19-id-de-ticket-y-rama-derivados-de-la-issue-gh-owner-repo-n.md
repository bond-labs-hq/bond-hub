---
id: "2026-11-19-id-de-ticket-y-rama-derivados-de-la-issue-gh-owner-repo-n"
title: "Id de ticket y rama derivados de la issue (gh-<owner>-<repo>-<n>)"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "tus propuestas valen, añade tambien que el titulo \"se genere\" de forma automatica a partir del ticket, pero que sea editable"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-nuevo-ticket.md#p1"
  - "branch: main"
  - "head: 33831cc"
---


## Context

El diálogo «Nuevo ticket» va a enlazarse a issues reales en vez de pegar la URL a mano. Hoy el id del ticket es ticket-<uuid8> y la rama feat/<id>, sin relación con la issue.

## Decision

Con issue enlazada: id del ticket gh-<owner>-<repo>-<n> y rama feat/<owner>-<repo>-<n>; para Jira (fase Jira), jira-<PROY>-<n> y feat/jira-<PROY>-<n>. Sin issue se mantiene ticket-<uuid8>. Id duplicado (misma issue enlazada dos veces) se rechaza en la creación.
