---
id: "2026-11-19-formulario-de-pi-carga-de-modelos-al-perder-foco-la-url-solo-lista-de-checkboxes-dialogo-con-scroll"
title: "Formulario de pi: carga de modelos al perder foco la URL, solo lista de checkboxes, diálogo con scroll"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"haz que la lista de modelos se cargue cuando pierde el foco el campo de url (añade alguna pequeña animacion mientras carga), quita el boton... no tiene sentido que tengamos el campo MODELOS y luego una lista seleccionable con checkboxes. Solo quiero la lista. El boton de Ok o de guardar ha desaparecido (probablemente haga falta scroll).\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-wizard-configuracion.md"
  - "branch: main"
  - "head: a37480f"
---


## Decision

En el formulario de pi del wizard: la lista de modelos se carga automáticamente cuando el campo base URL pierde el foco (si la URL es válida y ha cambiado), con una animación breve de carga; no hay botón «Cargar del provider». No hay campo de texto de modelos duplicado: la lista de checkboxes es la única interfaz de selección; solo si la carga falla aparece un campo compacto de escritura manual como respaldo. El diálogo es desplazable con los botones (Guardar/Cancelar) siempre visibles.
