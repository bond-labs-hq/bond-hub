---
id: "2026-11-19-la-config-de-agentes-modelos-lan-de-pi-etc-se-hornea-en-la-imagen-via-setup-sh-config"
title: "La config de agentes (modelos LAN de pi, etc.) se hornea en la imagen vía setup.sh --config"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"No solo quiero que montes las credenciales. Has de montar la config por ejemplo de PI, para que tenga acceso a mis modelos que ejecuto en mi lan\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md"
  - "branch: main"
  - "head: 33831cc"
---


## Context

El usuario ejecuta modelos en su LAN y quiere que pi dentro del contenedor los vea sin configuración en runtime.

## Decision

setup.sh acepta --config <dir> con el árbol de configuración por agente (pi: models.json con providers LAN; codex: config.toml; claude: settings.json; copilot/agy según verificación D-C) y lo instala en el home del usuario runner del contenedor, validado y con permisos estrictos. Solo config no secreta (URLs base, ids de modelo); los tokens siguen por stdin.
