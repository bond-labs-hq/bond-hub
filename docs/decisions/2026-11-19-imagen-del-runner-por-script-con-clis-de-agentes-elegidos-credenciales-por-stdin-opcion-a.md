---
id: "2026-11-19-imagen-del-runner-por-script-con-clis-de-agentes-elegidos-credenciales-por-stdin-opcion-a"
title: "Imagen del runner por script con CLIs de agentes elegidos; credenciales por stdin (opción A)"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"A de momento, vemos que tal funciona y de ahi iteramos\" y \"si\" a guardar el plan con D-A..D-E"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md"
  - "branch: main"
  - "head: 33831cc"
---


## Context

Primer arranque sin agentes ni credenciales configurados; la imagen actual solo instala pi de los 7 agentes soportados. El usuario quiso un script que reciba agentes y credenciales y producir una imagen ejecutable sin más pasos.

## Decision

runner/setup.sh instala en la imagen los agentes elegidos (soporte inicial: pi, claude, codex, agy, copilot) más gh y la CLI de Azure DevOps, con versiones fijadas. La imagen se construye con esa selección y queda lista para «ejecutar y listo». Las credenciales viajan por stdin en cada run como hasta ahora (D7/D8); horrearlas en la imagen (--credentials) es opcional y convierte la imagen en secreto local que nunca se sube a un registry.

## Rejected alternatives

Hornear credenciales en la imagen (riesgo de extracción vía docker history/save; rechazada de momento: opción A). Wizard de selección en la UI (aplazado a un plan de configuración aparte).
