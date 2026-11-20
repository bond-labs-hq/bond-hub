---
id: "2026-11-19-d-i-d-j-config-de-bond-pi-horneada-desde-el-wizard-sin-claves-y-supi-en-la-imagen"
title: "D-I/D-J: config de bond/pi horneada desde el wizard (sin claves) y supi en la imagen"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "Misma aprobación del usuario: «generamos desde el app la instalacion de bond con los valores de lo que ya tenemos configurado»."
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md#p4"
  - "branch: main"
  - "head: a37480f"
---


## Context

El wizard guarda proveedores y modelo de sugerencias, pero el horneado de imagen necesita una fuente de config curada; y el supi/config.json inyectado por run es inerte si el paquete no está en la imagen.

## Decision

El `config_dir` del build lo genera bond-app desde el estado del wizard (proveedor(es) de pi `models.json`, `~/.bond/config.toml` con update auto-off, modelo de sugerencias); `setup.sh` lo hornea en el home `runner`. El horneado rechaza explícitamente claves/tokens: esos siguen viajando por stdin en cada run (D-A/D-E). El paquete supi (`@mrclrchtr/supi-prompt-suggestions`, versión fijada en `versions.env`) se instala en la imagen cuando `pi` está en `AGENTS`; el manifiesto `/opt/runner-agents` lista bond y supi.
