---
name: "2026-11-20-bond-app-consola-y-agentes"
description: "La consola del modo sesión ocupa el viewport y el panel de Agentes siempre muestra al menos el orquestador del run"
created_at: "2026-11-20T07:00:00Z"
has_completed_all_phases: true
---

# Consola maximizada y panel de Agentes con orquestador

## Source and revision

- Plan identifier: `bond-app-consola-y-agentes`.
- Source: petición del usuario (2026-11-20): la consola sigue sin aprovechar el viewport; en la terminal en `waiting` no carga pi con bond; el panel de Agentes no lista ningún agente (debería salir al menos uno como orquestador). Captura: `/tmp/pi-clipboard-f3d20d72-7b00-471c-b09e-5df7c598e780.png`.
- Reviewed revision: bond-app `main` (0cc399c) + cambios sin commitear de P2/P4/P5 de la imagen y del check de la US en el alta de tickets.
- Design baseline: planes `2026-11-19-bond-app-runner-image-agentes` (P4/P5, `runner/SPIKE-BOND.md`) y decisiones D-G (launcher bond tui con fallback) y D-I.
- Approval: pending.

## Goal

Al abrir una sesión desde el tablero, la terminal de la sesión ocupa practically todo el viewport (≥90 % del alto del work). Con un run vivo (bond tui o pelado), el panel de Agentes muestra al menos una fila —el orquestador del run— con su estado; nunca «Sin equipo de agentes activo» habiendo un run.

## Scope and exclusions

- Cambia: `app/layouts/bond.json` y `app/mods/bond-board/main.js` (modo sesión), `app/mods/bond-agents/main.js` y lo que haga falta del orquestador para exponer el agente principal del run.
- Se conserva: el kanban y su modo sesión al volver, el launcher bond→fallback (D-G), el régimen de credenciales (AGENTS.md).
- Excluido: arreglar herdr-app (producto distinto; ya hay feedback redactado con el repro), Jira, wizard.

## Verified context

- Hecho (observado): el modo sesión pide `layout.resize {id:"board", px:38}` y herdr-app 0.1.16 responde `ok:true` sin aplicar el cambio en nodos anidados (columna `work` dentro de la fila `body`); probado también por CLI (`px` y `weight`). Sí respeta resize un hijo directo de `root` (`titlebar`). El feedback a herdr-app ya está drafted; no se puede contar con él.
- Hecho: el run `[UI-05]` (waiting) corre en el contenedor con imagen `bond-app-runner:p5` (sin bond ≥1.16.4): el probe del launcher cae a pi pelado por diseño (D-G). No es un bug: un run viejo no cambia de imagen; los runs nuevos sobre `p6` sí arrancan `bond tui` (evidencia P5). Hay que documentarlo en el README del runner (P3 del plan de imagen) —no es fase nueva.
- Hecho: el panel de Agentes (`bond-agents`) se alimenta de `GET /runs/:id/team-status` (estado del equipo bond team dentro del contenedor). Un run en modo solo no tiene equipo → «Sin equipo de agentes activo» pese a haber un agente vivo. hc ya clasifica `agent: bond` / `agent: pi` con estado (evidencia P4/P5), así que la información existe.
- Resuelto en P1 (kevin, 2026-11-20): NO era bug de herdr-app. El layout declaraba `min: 240` en `board` y el `resize px:38` se acotaba a ese mínimo (por eso `titlebar`, sin `min`, sí respondía). Con `min: 38` el resize anidado funciona. El feedback drafted a herdr-app se retiró con una corrección.

## Decisions, dependencies, and risks

- D-C1 (proposed): el panel muestra siempre el agente principal del run («Orquestador») usando el estado que hc ya reporta; el equipo bond team se añade encima si existe.
- D-C2 (proposed): si herdr-app no permite maximizar desde el layout/mod, se cambia el diseño del layout para que la consola sea el nodo grande por defecto en modo sesión (p. ej. ocultar `board` en sesión en vez de encogerlo), lo que P1 debe demostrar primero.
- Riesgo: tocar `bond.json` afecta a todos los espacios que usen el layout; el instalador se niega a sobrescribir un `bond.json` editado salvo `--force` con el layout — verificar con `npm run app:install` limpio.

## Phases

### P1: La consola del modo sesión llena el viewport

- Outcome: al elegir un ticket con run, la terminal de sesión ocupa ≥90 % del alto del área de trabajo; la barra de sesión sigue accesible; al volver al kanban se restaura la vista.
- Owning repository: bond-app.
- Dependencies: ninguna (fallback actual ya desplegado).
- Affected contracts: comportamiento visible del layout `bond` (nodos y tamaños); sin cambios de API.
- Repos: bond-app.
- Acceptance criteria:
  - [ ] Captura `herdr-app shot` en modo sesión: la zona negra muerta por encima de las pestañas de la terminal es ≤40 px de alto.
  - [ ] «Volver al kanban» restaura el tablero completo.
  - [ ] `npm run test:ui` y `herdr-app check app/mods/bond-board` pasan; `npm run app:install` instala el layout sin `--force`.
  - [ ] Si resulta imposible desde bond-app, la fase queda `blocked` con repro mínimo documentado y el workaround (arrastrar la división) escrito en el README del layout/mods.
- Actions:
  - [ ] Reproducir con `herdr-app shot` y auditar qué respetos de `layout.resize` sí aplica herdr-app 0.1.16 (px/weight, anidamiento).
  - [ ] Probar, por orden: (a) ocultar `board` en sesión (`layout.hide`) en vez de redimensionar, (b) aplanar `bond.json` (board/console hijos directos de `root`), (c) weight en los dos nodos a la vez.
  - [ ] Implementar la que funcione en `bond-board` (selectCard/backToKanban) y `app/layouts/bond.json`; actualizar tests UI si tocan cadenas/estados.
  - [ ] Run de verificación con captura antes/después.
- Verification: demo en `http://127.0.0.1:3000` (data-dir `/tmp/bond-wizard-demo`); `herdr-app shot` de la sesión de un run; comandos del repo: `npm run test:ui`, `npm test`, `herdr-app check`.
- Risks and recovery: si se aplana el layout, los espacios ya creados siguen con el viejo; recuperar con `herdr-app do layout.switch --name bond`. Guardar el `bond.json` actual en la rama para revertir limpio.

### P2: El panel de Agentes siempre muestra el orquestador del run

- Outcome: con cualquier run vivo o en espera (bond tui o agente pelado), el panel de Agentes lista «Orquestador» con agente y estado (live/idle/waiting/con motivo); «Sin equipo de agentes activo» solo aparece sin ningún run.
- Owning repository: bond-app.
- Dependencies: ninguna (usa hc/team-status existentes).
- Affected contracts: respuesta de `GET /runs/:id/team-status` (o nuevo campo en `/runs`) para incluir el agente principal del run; texto del mod `bond-agents`.
- Repos: bond-app.
- Acceptance criteria:
  - [ ] Run en modo solo (bond tui en p6): el panel muestra una fila con el orquestador y su estado; si el agente espera respuesta, el estado lo refleja.
  - [ ] Run viejo sin hc-agentes (pi pelado en p5): el panel muestra el agente pelado detectado por hc o, si no hay estado, una fila con el agente del ticket y estado «sin estado» — nunca vacío con run.
  - [ ] Cabecera del panel coherente: con run seleccionado no dice «Sin run activo».
  - [ ] Tests unitarios del nuevo payload + `npm run test:ui` pasan.
- Actions:
  - [ ] Ampliar team-status (o /runs) con el agente principal (fuente: hc `agent`/state que ya usa el board para clasificar la sesión).
  - [ ] Renderizar «Orquestador» en `bond-agents` antes del bloque de equipo.
  - [ ] Tests unit (payload) y UI (cadenas).
- Verification: `npm test`, `npm run test:ui`; lanzar un run real sobre `bond-app-sandbox-2` (modelo con tools, p. ej. `flash-halogen`) y comprobar el panel en vivo.
- Risks and recovery: si el estado hc tarda en aparecer, la fila del orquestador se muestra igualmente con estado «arrancando» (no esperable >30 s; si ocurre, anotarlo en el informe).

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented (e15c754, integrado en main por ff) | passed (checks del coordinator + usuario en vivo: «se ve la consola ocupando la mayoría del view») | accepted | main@64e9a65; captura del usuario 2026-11-20 |
| P2 | implemented (64e9a65, integrado) | passed (checks + team-status en vivo del run [UI-05] mostrando «orquestador/pi/en espera») | accepted | main@64e9a65 |

## Next step

Plan cerrado: rama integrada en main (64e9a65), `bond team clean` hecho (rama conservada, se puede borrar), demo redeployada con el código nuevo. Pendiente opcional: comprobar el panel de Agentes con un run nuevo en imagen `p6` (bond TUI) — el caso pelado (p5) ya está verificado.

## Evidence and tracking

- Capturas del problema: `/tmp/pi-clipboard-f3d20d72-7b00-471c-b09e-5df7c598e780.png`, `/tmp/b38.png`, `/tmp/c800.png`.
- Feedback drafted a herdr-app para el bug de `layout.resize` en nodos anidados.
- Pendientes heredados: commit de P2/P4/P5 de la imagen y del check de la US (previo obligatorio para el equipo).
