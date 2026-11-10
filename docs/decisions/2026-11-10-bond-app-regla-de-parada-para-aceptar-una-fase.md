---
id: "2026-11-10-bond-app-regla-de-parada-para-aceptar-una-fase"
title: "bond-app: regla de parada para aceptar una fase"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «si, adoptamos la regla y cerramos P1»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: d9c831b"
---


## Context

En P1 el bucle implementar-verificar-revisar llegó a cuatro rondas sin un criterio de fin; a partir de la segunda, buena parte de los hallazgos los introducían los propios arreglos.

## Decision

Una fase se acepta cuando (1) pasa su verificación (typecheck, unitarias e integración) ejecutada por el orquestador, no según el informe del agente; (2) cada criterio del plan está cumplido o marcado pendiente con motivo; y (3) el revisor no tiene hallazgos altos. Los medios y bajos restantes no abren otra ronda: se anotan en el plan como deuda conocida y solo se corrigen antes si tocan seguridad o fugas de credenciales, o si el usuario lo pide.

## Rejected alternatives

Seguir con rondas hasta que el revisor no encuentre nada: descartado (rendimientos decrecientes y regresiones introducidas por los arreglos).
