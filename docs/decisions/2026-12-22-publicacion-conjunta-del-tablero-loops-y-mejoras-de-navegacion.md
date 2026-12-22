---
id: "2026-12-22-publicacion-conjunta-del-tablero-loops-y-mejoras-de-navegacion"
title: "Publicación conjunta del tablero, loops y mejoras de navegación"
status: "accepted"
date: "2026-12-22"
decided_by: "agent:codex"
accepted_by: "incluyamos todo y saquemos una superversion con todas las novedades"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "pr: https://github.com/bond-labs-hq/bond-app/pull/32"
  - "pr: https://github.com/bond-labs-hq/bond-orchestrator/pull/29"
  - "pr: https://github.com/bond-labs-hq/bond/pull/6"
  - "branch: main"
  - "head: 1908f04"
---


## Context

Las dependencias, el equipo por rol y el loop supervisado requieren cambios coordinados en la aplicación, la CLI y el orquestador. Las correcciones de navegación y terminal también están listas para integrarse.

## Decision

Integrar todas las novedades en main y publicarlas juntas en la serie Bond 1.5, con bond-orchestrator 0.9 y la corrección de delegación de bond 1.19.1. Mantener el modo libre e identificar las versiones necesarias en las notas y en las guías.

## Rejected alternatives

Separar el mapa y la API en lanzamientos independientes dejaría controles que un servicio desactualizado no puede atender.
