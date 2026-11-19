---
id: "2026-11-19-el-wizard-construye-providers-de-pi-desde-url-y-modelos-nada-de-pegar-json"
title: "El wizard construye providers de pi desde URL y modelos; nada de pegar JSON"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"en la configuracion de PI, no tiene sentido lo que me pides... Lo normal es que me pidieras las URL y construyeras los providers, no tiene sentido que escribamos un json.\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-wizard-configuracion.md"
  - "branch: main"
  - "head: d072382"
---


## Decision

En el paso 2 del wizard, la configuración de pi para modelos locales/OpenAI-compatibles NO pide pegar un models.json. El wizard pide provider (nombre), base URL, API key opcional y lista de ids de modelos (uno por línea), y construye él la entrada de providers de models.json con defaults sanos (api: openai-completions, coste 0, texto+imagen, contexto por defecto 131072), que se guarda con el mecanismo de credenciales existente (PUT /settings/credentials/pi). Mantener un modo avanzado de pegado del JSON completo para casos raros.
