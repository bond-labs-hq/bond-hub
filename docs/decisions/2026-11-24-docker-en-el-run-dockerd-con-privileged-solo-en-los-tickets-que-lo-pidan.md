---
id: "2026-11-24-docker-en-el-run-dockerd-con-privileged-solo-en-los-tickets-que-lo-pidan"
title: "Docker en el run: dockerd con --privileged, solo en los tickets que lo pidan"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "dockerd con --privileged; check por ticket; checks en Ajustes → Imagen; «la idea no es instalar nada en el equipo anfitrión, ya que somos máquinas windows, mac y linux» (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-ajustes-imagen"
  - "branch: main"
  - "head: f4b1b98"
---


## Context

Muchos proyectos traen devcontainer y necesitan Docker dentro del run. bond-app corre en Windows y Mac (Docker Desktop) y en Linux (Docker Engine) y no debe instalar nada en el anfitrión, lo que descarta sysbox. Los agentes trabajan con permisos saltados: lo que pueda el contenedor, lo puede el agente.

## Decision

La imagen puede llevar Docker (grupo docker del catálogo: docker-ce, containerd, buildx y compose de los repos oficiales). Un ticket con «Docker en el run» arranca su contenedor con --privileged y un volumen anónimo propio para /var/lib/docker; el entrypoint levanta dockerd y runner entra en el grupo docker. Sin el check, el contenedor sigue como hoy (sin privilegios extra). El check viene marcado por defecto si el repo trae .devcontainer. Los SDK siguen siendo grupos opcionales del catálogo, desmarcados por defecto. Riesgo aceptado: en Linux un run con Docker puede tomar el anfitrión; en Windows y Mac, la VM de Docker Desktop.

## Rejected alternatives

Podman rootless dentro de la imagen: sin --privileged, pero menos compatible con devcontainers. Socket del Docker anfitrión: root en el anfitrión y Docker compartido entre runs (rompe dos reglas del proyecto). Sysbox: exige instalarlo en el anfitrión.
