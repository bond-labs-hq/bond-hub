---
id: "2026-11-23-d-aa-cada-run-recibe-todas-las-credenciales-configuradas-no-solo-la-del-agente-del-ticket"
title: "D-AA: cada run recibe todas las credenciales configuradas, no solo la del agente del ticket"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "«revisalo» (usuario, 2026-11-23, pidiendo arreglar la delegación pi→agy sin credenciales)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "commit: bond-app 825c068"
  - "plan: docs/plans/2026-11-20-bond-app-agy-login-oauth.md"
  - "branch: main"
  - "head: 41af854"
---


## Context

En una prueba real, un run de pi delegó en agy con bond-team dentro del contenedor y agy se quedó en la pantalla de OAuth: P2 solo inyectaba la credencial del agente del ticket.

## Decision

Al arrancar un run no-hub se inyectan en el contenedor todas las credenciales configuradas en bond-app (gy-login agy incluida), no solo la del agente del ticket; el análisis del hub sigue recibiendo únicamente la de pi (M-1, contenido no confiable).

## Rejected alternatives

Inyectar bajo demanda cuando bond pida sesión para un agente delegado (descartado: exige un canal agente↔orquestador nuevo); prohibir delegación cross-agente en runs (va contra el caso de uso que pidió el usuario).

## Consequences

El contenedor de un run puede contener dos sesiones del mismo usuario (pi y agy), con el mismo permiso 0600 por stdin. Si algún día las credenciales fueran de usuarios distintos, habría que volver a un modelo por agente.
