---
id: "2026-11-19-multiselector-de-modelos-cargado-del-provider-y-modelo-de-sugerencias-estilo-bond-setup"
title: "Multiselector de modelos cargado del provider y modelo de sugerencias estilo bond setup"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"la parte de modelos ha de ser un multiselector una vez pongamos la url, ha de cargarse una lista y que se puedan seleccionar los modelos. Ademas te falta al igual que usamos para el setup, lo que se pueda activar un modelo pequeñito para las sugerencias.\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-wizard-configuracion.md"
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md"
  - "branch: main"
  - "head: 6e58189"
---


## Decision

En el paso 2 del wizard, la lista de modelos de pi NO se escribe a mano: al poner la base URL el orquestador consulta GET {base}/models (endpoint proxy nuevo POST /api/v1/setup/models con base_url y api_key opcional, timeout corto, sin log de claves) y el wizard muestra un multiselector con checkboxes. Entre los modelos seleccionados se puede marcar uno «para sugerencias» (estilo bond setup: heurística free → nombre barato → primero; opción «sin sugerencias» disponible). La elección se guarda en el estado de setup y el orquestador la aplica por run escribiendo ~/.pi/agent/supi/config.json (promptSuggestions.model) junto al models.json; la instalación del paquete supi con pin corresponde al runner/setup.sh (plan de imagen).
