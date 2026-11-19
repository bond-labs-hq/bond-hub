---
id: "2026-11-19-sin-volumen-de-trabajo-compartido-en-el-runner-el-trabajo-vive-en-git"
title: "Sin volumen de trabajo compartido en el runner; el trabajo vive en git"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"A de momento, vemos que tal funciona y de ahi iteramos\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md"
  - "branch: main"
  - "head: 33831cc"
---


## Context

El usuario propuso montar un volumen de trabajo por imagen para no perder trabajo al rehacer la imagen por credenciales caducadas.

## Decision

No se montan volúmenes de trabajo compartidos en los contenedores del runner: cada run clona y trabaja sobre su rama, y el entregable es commit+PR, por lo que rehacer la imagen no pierde trabajo. La opción de volumen por ticket para reanudación (opción C) queda aplazada hasta ver cómo funciona la opción A.

## Rejected alternatives

Volumen de trabajo compartido (choca con la regla de no compartir volúmenes y con el aislamiento uid 10001); volumen por ticket no compartido (aplazado, opción C).
