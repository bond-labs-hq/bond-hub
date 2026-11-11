---
id: "2026-11-11-bond-app-el-frontend-es-herdr-app-con-layout-y-mods-propios-y-la-sesion-del-run-se-abre-con-hc-por-docker-exec"
title: "bond-app: el frontend es herdr-app con layout y mods propios, y la sesión del run se abre con hc por docker exec"
status: "accepted"
date: "2026-11-11"
decided_by: "agent:claude/reviewer-1"
accepted_by: "«no quiero un segundo frontend, quiero que esto sea el frontend. Es menos esfuerzo y la UI va a dar un salto adelante. Para mi BOND-APP es lo que hemos montado con ese frontend de herdr modificado (con layout personalizado y utilizando docker por detras)» (usuario, 2026-11-11); backend: «Se queda el orquestador»; P2: «Integrarla y luego quitar la web»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "docs/plans/2026-11-10-bond-app.md"
  - "branch: main"
  - "head: ee78a70"
---


## Context

Tras P2 (tablero web) se probó herdr-app 0.1.12 con herdr-core (hc) 0.1.17: hc machine add --via 'docker exec -i -u runner <ctr> sh -c' --install conecta con un contenedor endurecido como en P1, sin SSH; la app muestra el contenedor como máquina, abre su terminal y un mod lee /api/v1/tickets con el token. Prueba en el hub, 2026-11-11.

## Decision

La interfaz de bond-app es herdr-app con un layout propio (bond) y mods propios: tablero kanban de tickets, acciones de run y ajustes. El orquestador de P1/P2 sigue siendo el backend (Docker, SQLite, presupuesto, credenciales, timeouts) y los mods hablan con su API local con el token de D13. La sesión de cada run se abre con herdr-core: cada contenedor lleva hc y el orquestador lo registra como máquina de hc por docker exec, sin SSH. El tablero web de P2 y el adjunto por SSH se retiran.

## Rejected alternatives

herdr-app como segundo frontend junto al tablero web: descartada por el usuario, duplica esfuerzo. Todo dentro de los mods sin orquestador: descartada, timeouts y presupuesto solo funcionarían con la app abierta y habría que rehacer P1. Mantener SSH para el adjunto: descartada, docker exec lo hace sin claves ni puertos.

## Consequences

Sustituye a D15 (clave SSH 0600) y a D17 (tablero servido en el mismo origen); en la memoria de bond-app sustituye al adjunto por SSH (D11) y la propuesta de cómo servir el tablero queda rechazada. La imagen deja sshd y lleva hc con versión fijada. herdr-app y hc están en 0.1.x: hay que fijar versiones. Sin arrastrar y soltar entre columnas (gpui solo admite soltar ficheros): lanzar un run es un botón o menú. Solo escritorio.
