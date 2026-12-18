---
id: "2026-12-18-en-un-hub-sin-contenedor-las-raices-de-trabajo-de-los-sub-agentes-incluyen-los-repos-enlazados-de-hub-toml-y-sus-worktrees"
title: "En un hub sin contenedor, las raíces de trabajo de los sub-agentes incluyen los repos enlazados de hub.toml y sus worktrees"
status: "accepted"
date: "2026-12-18"
decided_by: "agent:pi/gru"
accepted_by: "/acepto"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "run: feat/gh-bond-labs-hq-bond-hub-12"
  - "branch: main"
  - "head: 24456ad"
---


## Context

En un ticket dockerless cuja carpeta es un hub, los agentes de `bond team` trabajan en worktrees de los repositorios enlazados (otros repositorios git), fuera de las raíces que hostSubAgentList construía (la carpeta del ticket y los worktrees del propio hub). Sin etiquetas bond.run propagadas, esos terminales quedaban fuera del panel Agentes en /team-status y /terminals (bond-hub#12).

## Decision

hostSubAgentList calcula las raíces con la nueva función exportada hostSubAgentRoots(hostPath): la carpeta del ticket, sus worktrees de git, y —si hay hub.toml— el checkout de cada repositorio enlazado (bajo la grafía del symlink y bajo su realpath) más los worktrees de git de cada uno. hostSubAgentTerminals no cambia: el reconocimiento es por cwd dentro de esas raíces; las terminales etiquetadas con otro run (listado o detalle) siguen excluidas.

## Rejected alternatives

Exigir/probar solo la etiqueta bond.run en el detalle: no basta, porque bond team no propaga la etiqueta del líder a sus agentes (según el ticket, añadir la etiqueta solo al detalle no resolvió el panel). Propagar etiquetas desde bond: tocaría el contrato de lanzamiento de bond team; fuera del alcance de la regresión propuesta.

## Consequences

Todo hub dockerless lista a los agentes de bond team sin duplicados; añadir un repo enlazado nuevo no requiere cambios en el orquestador. La función es exportada y testeable (tests/unit/host-subagent-hub.test.ts cubre /team-status y /terminals con listado sin etiquetas y una terminal de otra ejecución).
