---
id: "2026-11-25-el-canal-bond-app-pr-va-por-docker-exec-fifo-en-el-contenedor-sin-red"
title: "El canal bond-app pr va por docker exec (FIFO en el contenedor), sin red"
status: "accepted"
date: "2026-11-25"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "acepto la decisión del FIFO (usuario, 2026-11-25)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-25-bond-app-instalador.md"
  - "branch: main"
  - "head: 950a44b"
---


## Context

D6 movía bond-app pr del socket Unix montado a HTTP del contenedor al anfitrión. Probado en la máquina del usuario (CachyOS, ufw activo): el contenedor no llega al anfitrión ni por la pasarela de su red ni por host.docker.internal (timeout); abrir el cortafuegos exige sudo, que el instalador no usa (D2).

## Decision

El orquestador mantiene un docker exec por run leyendo un FIFO del contenedor (/var/run/bond-app/pr.fifo); bond-app pr escribe en él la petición con el token del run (pr.env 0600 por stdin) y espera el resultado en un fichero que el orquestador escribe por docker exec. Sin puertos ni sockets montados; igual en Linux, macOS y Windows (Docker Desktop). Al reiniciar el orquestador se restablece para los runs vivos.

## Rejected alternatives

HTTP del contenedor al anfitrión (bloqueado por ufw/firewalld sin sudo); mantener el socket Unix montado (no funciona con Docker Desktop en Windows); sondear un fichero de petición cada pocos segundos (un docker exec por run y sondeo).
