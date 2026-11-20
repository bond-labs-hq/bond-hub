---
name: "2026-11-20-bond-app-modelo-defecto-y-borrado"
description: "Modelo de trabajo por defecto para pi en la configuración, y borrado de tickets accesible desde la tarjeta"
created_at: "2026-11-20T09:40:00Z"
has_completed_all_phases: true
---

# Modelo por defecto de pi y borrado de tickets accesible

## Source and revision

- Plan identifier: `bond-app-modelo-defecto-y-borrado`.
- Source: petición del usuario (2026-11-20): `qwen3.5-2b` (sin tools) debe quedar solo para sugerencias; falta en la config poder señalar el modelo por defecto de pi; y de los tickets en ERROR no se puede borrar.
- Reviewed revision: bond-app `main` `447f91b`.
- Approval: usuario «venga y pon a agy a currar en ese plan» (2026-11-20).

## Goal

Sin tocar el modelo de sugerencias, el setup tiene un «modelo de trabajo por defecto» para pi que se elige en el wizard, se edita en Ajustes y se inyecta al lanzar runs cuyo ticket no especifique modelo. Además, cada tarjeta del tablero tiene un botón visible «⋯» que abre el menú de la tarjeta, desde el que se puede borrar un ticket en ERROR.

## Scope and exclusions

- Cambia: selección de setup (`default_model`), wizard (paso de modelos), panel Configuración de `bond-settings`, lanzamiento de runs en el orquestador, tarjetas de `bond-board`.
- Se conserva: `suggestions_model` y su heurística; el modelo del ticket si se fija explícitamente manda sobre el default; clic derecho sigue abriendo el menú.
- Excluido: reconstruir la imagen (la inyección es por argv en el lanzador), borrar ramas, Jira.

## Verified context

- Hecho: el dialog de nuevo ticket no manda `model` → ticket con `model: null` (ticket-repo `input.model || null`) y pi cae al modelo horneado del provider (el primero de la lista, `qwen3.5-2b`, sin tools: run [P5] agotó timeout así).
- Hecho: el menú de tarjeta («Borrar ticket…», ítem sin condición en `renderCardMenu`) solo se abre con `on_mouse_down("right")` en la tarjeta; nada lo sugiere visualmente. `deleteTicket` y `DELETE /tickets/:id` funcionan (verificado por API sobre un ticket en failed).
- Hecho: `suggestions_model` vive en la selección del setup (GET/PUT `/setup`) y el panel Configuración de `bond-settings` ya tiene UI de edición; el lanzador pasa `--model ticket.model` solo si el ticket lo tiene (orchestrator ~2134/2936).

## Decisions, dependencies, and risks

- D-M1 (con el plan, usuario 2026-11-20): `default_model` se pide en el wizard solo si `pi` está entre los agentes elegidos; es editable después en Ajustes. (proposed→aceptada al aprobar el plan)
- D-M2 (con el plan): la inyección del default es en el lanzador (argv `--model`), no horneada en la imagen: cambiar el default no exige rebuild.
- Riesgo: tocar el argv del lanzador toca también el modo hub; los tests del launcher (launcher-bond.test.ts) deben cubrir la regresión.

## Phases

### P1: Modelo de trabajo por defecto de pi

- Outcome: en un setup con pi, el wizard y Ajustes permiten elegir «modelo de trabajo por defecto»; un run de un ticket sin modelo arranca pi con ese modelo; sugerencias sigue con el suyo.
- Owning repository: bond-app.
- Dependencies: ninguna.
- Affected contracts: GET/PUT `/setup` (campo `default_model` en la selección); argv del lanzador para `agent: pi` sin modelo en el ticket.
- Repos: bond-app.
- Acceptance criteria:
  - [ ] `PUT /setup {default_model}` guarda y `GET /setup` devuelve; valida cadena `provider/model`-como-suggestions o null; solo tiene sentido con pi (ignorable sin él).
  - [ ] Wizard: selector de modelo por defecto (mismo listado de modelos del provider que sugerencias) visible solo con pi seleccionado; pre-selección razonable (primero con tools si se puede, si no primero).
  - [ ] Ajustes: editable junto al de sugerencias.
  - [ ] Lanzador: ticket sin `model` y agente `pi` → `--model <default_model>`; ticket con modelo explícito → el del ticket; sin default configurado → comportamiento actual.
  - [ ] Dialog de nuevo ticket: campo modelo opcional con placeholder «por defecto».
  - [ ] Tests unit (setup api, argv lanzador incluyendo hub) y UI pasan.
- Actions:
  - [ ] Implementar campo en `setup.ts`/settings-repo, rutas `/setup`, orquestador (puntos de argv ~2134, ~2936 y hub si aplica), wizard y `bond-settings`.
  - [ ] Tests unitarios y UI; nota en README wizard si procede.
- Verification: `npm test`, `npm run test:ui`; en la demo: PUT default a `llamaswap/halogen-npu/flash-halogen`, lanzar run sin modelo y verificar `hc get` argv lo incluye.
- Risks and recovery: si un default inválido rompe el arranque de pi, el run falla igual que hoy con modelo malo; sin migración de datos (campo ausente = comportamiento actual).

### P2: Menú de tarjeta accesible (⋯) y borrado de tickets en ERROR

- Outcome: cada tarjeta muestra un botón «⋯» que abre el menú existente (incluido «Borrar ticket…»); borrar un ticket en ERROR lo quita del tablero con confirmación.
- Owning repository: bond-app.
- Dependencies: ninguna.
- Affected contracts: UI de tarjeta de `bond-board` (botón nuevo `card-menu-btn-<id>`); sin cambios de API.
- Repos: bond-app.
- Acceptance criteria:
  - [ ] «⋯» visible en la tarjeta (cabecera o pie, sin romper el layout actual); clic abre `bond-card-menu`; el clic en «⋯» no abre la sesión ni lanza.
  - [ ] Desde un ticket en ERROR: «Borrar ticket…» → diálogo de confirmación → la tarjeta desaparece (polling lo confirma).
  - [ ] Clic derecho sigue abriendo el menú.
  - [ ] `npm run test:ui` cubre el botón; `herdr-app check app/mods/bond-board` pasa.
- Actions:
  - [ ] Añadir el botón a la tarjeta con `stop_propagation` y `openCardMenu`.
  - [ ] Test UI de la cadena/id nuevo.
- Verification: demo en vivo: borrar un ticket failed por la UI; captura.
- Risks: ninguno estructural; cuidado con el hover/click del pie que ya dice «Haz clic para…».

### P3: Selector de modelo por agente en «Nuevo ticket»

- Outcome: en el diálogo «Nuevo ticket», al elegir un agente el campo «Modelo» pasa a ser un selector con los modelos configurados de ese agente, con «(por defecto)» como primera opción preseleccionada; hoy es un campo de texto libre y no se puede elegir el default.
- Owning repository: bond-app.
- Dependencies: P1 (default_model en la selección del setup).
- Affected contracts: `PUT/GET /api/v1/setup` gana `models: string[]` (ids completos `provider/id` de los modelos marcados del wizard para pi); diálogo create de `bond-board`; wizard de `bond-settings` al guardar.
- Acceptance criteria:
  - [ ] El wizard envía en `PUT /setup` la lista de modelos marcados de pi (`models`) junto a `default_model`; `GET /setup` la devuelve (`models`, `[]` si nunca se guardó). Se persiste en settings-repo (`pi_models`), nunca claves.
  - [ ] Diálogo «Nuevo ticket»: con agente `pi`, campo «Modelo» como selector de una sola opción: primero «(por defecto — <default_model>)», luego los `models` del setup; si la lista viene vacía, se mantiene el input libre actual como fallback.
  - [ ] Con agente distinto de pi (D-D: el modelo solo aplica a pi), el campo «Modelo» se oculta y no se envía.
  - [ ] Crear con «(por defecto)» → `ticket.model = null` (el lanzador inyecta el default, ya implementado en P1); elegir un modelo de la lista → `ticket.model = provider/id`.
  - [ ] `npm test`, `npm run test:ui` y `herdr-app check app/mods/bond-board app/mods/bond-settings` pasan.
- Actions:
  - [ ] settings-repo: clave `pi_models` (JSON, tolerante a dato corrupto = `[]`); ruta `/setup` (PUT acepta `models` string[], sanitize; GET la incluye).
  - [ ] Wizard (`bond-settings`): incluir `models` en el PUT donde ya manda `default_model`; precargar de `GET /setup` al abrir.
  - [ ] `bond-board` create: al init del view hacer `GET /setup` (spawn ya existe), render del selector, cambio de agente oculta/muestra; el submit manda `model: null` o el id elegido.
  - [ ] Tests: setup-api (acepta/valida `models`), settings-repo, UI del selector en create.
- Verification: demo en vivo: wizard guarda `models`; «Nuevo ticket» con pi muestra «(por defecto — llamaswap/halogen-npu/flash-halogen)» + lista; crear con default y con modelo explícito y comprobar argv del run.
- Risks: setups anteriores al fix no tienen `pi_models` → fallback input libre; sin migración.

### P4: Bondificación automática de repos en el run (D-U) — RAMA NUEVA p4

- Outcome: si el repo clonado de un run no está bondificado (no existe `.bond/bond.toml`), el orquestador ejecuta en el contenedor `bond init --yes --agents <agente>` antes de lanzar al agente, commitea el resultado como commit propio «chore: bond init» en la rama de feature, y el lanzador usa `bond tui` (con statusbar de bond). Cada ticket trae un toggle «Bondificar el repo si no lo está» marcado por defecto; desactivado, el run se comporta como hoy. Si algo falla, el run sigue exactamente como hoy (sondeo → lanzador pelado).
- Owning repository: bond-app.
- Dependencies: P5 del plan de imagen (launcher bond tui + probe, ya en main).
- Affected contracts: flujo de arranque de run en `src/core/orchestrator.ts` (nuevo paso entre la preparación del repo y `resolveAgentCommand`); campo nuevo `bondify` (boolean, defecto `true`) en ticket/`POST /tickets` y validación; checkbox en el diálogo «Nuevo ticket» de `bond-board`; comportamiento observable del PR primer commit.
- Acceptance criteria:
  - [x] Ticket gana `bondify: boolean` (defecto `true` si el cliente no lo manda); `POST /tickets` lo acepta (`false` explícito lo apaga) y se lista con el ticket.
  - [x] Diálogo «Nuevo ticket»: checkbox «Bondificar el repo si no lo está (bond init + commit propio)», marcado por defecto, junto al de llevar el cuerpo del issue; manda `bondify` en el create.
  - [x] Nuevo paso (`bondifyRepo` o similar): solo con `runnerLauncher === 'bond'` y `ticket.bondify !== false`; sondea `command -v bond` y `[ ! -f /workspace/repo/.bond/bond.toml ]` dentro del contenedor; si procede, `bond init --yes --agents <ticket.agent>` (el runner ya tiene `bond setup` hecho en la imagen, D-H), `git add -A` del resultado y commit `-m "chore: bond init"` con identidad local `-c user.name=bond-app -c user.email=bond-app@localhost`; registra un `agentEvent`/evento del run con lo que hizo.
  - [x] Si el repo ya tiene `.bond/bond.toml`, no toca nada. Si `bond init` o el commit fallan, log y continúa (probe de `resolveAgentCommand` decide como hoy); nunca bloquea ni invalida el run.
  - [x] El paso ocurre tras el clone/creación de rama y antes de `startTerminal`/`resolveAgentCommand`, así el probe ya ve `bond.toml` y lanza `bond tui`.
  - [x] Verificar en vivo que pi carga las Bond Extensions del repo recién bondificado (confianza de proyecto de pi): si pidiera confiar, asegurar la confianza desde el paso de bondificación (trust de pi no interactivo) y dejarlo cubierto con test.
  - [x] Tests unitarios del paso (ya bondificado, bond ausente, init fallido → sin commit, `bondify: false` → no ejecuta el sondeo) y `npm test`/`test:ui` en verde.
- Verification: e2e demo: crear repo sandbox sin bond, ticket contra él → primer commit del run «chore: bond init», argv `bond tui --agent pi`, pie de bond visible (`hc read`), PR incluye la bondificación; con «Bondificar» desmarcado, argv pelado y sin commit. Repo ya bondificado (sandbox-2): comportamiento idéntico a hoy.
- Risks: bond init escribe AGENTS.md si no existe (contenido genérico que el agente puede completar); el commit viaja al PR del usuario (deseado: la bondificación persiste); si el repo del usuario tiene hooks que bloquean el commit, se cae al pelado sin más.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented (4303cf3, integrado en main c42e78a) | passed (2026-11-20: 294/294 unit, 56/56 UI, checks; en vivo: demo con default_model=flash-halogen y run `run-20261120T110411-1ee44e` de ticket sin modelo arranca con `--model llamaswap/halogen-npu/flash-halogen`) | passed (usuario: «ahora el modelo funciona») | capturas /tmp/m1-m2-validacion.png; argv hc get |
| P2 | implemented (c42e78a, integrado) | passed (ídem de tests; botón «⋯» visible en captura) | pending (usuario validando) | ídem |
| P3 | implemented (de3ad20, integrado en main) | passed (296/296 unit, 56/56 UI, checks de bond-board y bond-settings; GET /setup devuelve models) | pending (usuario validando) | demo con models sembrados; captura /tmp/p3-board.png |
| P4 | implemented (a15f28c, integrado en main) | passed (2026-11-20: 302/302 unit, 56/56 UI; e2e en vivo con bond-app-sandbox-4 sin bondificar: commit «chore: bond init» primero en feat/ticket-109e2ae3, argv `bond tui --agent pi -- --model llamaswap/flash-halogen`, pie de bond visible con `hc read`, bondify=true por defecto en POST /tickets) | passed (usuario: «dale») | run-20261120T130746-41299c; docker exec git log |

Nota: el 2026-11-20 se corrigió la siembra de la demo — los ids válidos del proveedor son `llamaswap/flash-halogen` y `llamaswap/qwen3.5-2b` (sin `halogen-npu`).

Nota P2 (post-revisión): bug encontrado al validar — los diálogos abiertos desde el menú «⋯» nacían zombis (closeOverlay+openOverlay en el mismo clic); reparado en main `830a207` (decisión D-T).

## Next step

Validación del usuario en la demo: borrar el [P5] failed con «⋯ → Borrar ticket…», ver el [M1] completado (heredando flash-halogen) y revisar el selector del default en Ajustes. Al aceptar: casillas del plan, borrar ramas y cerrar.

## Evidence and tracking

- Demo: API 127.0.0.1:3000 (data-dir /tmp/bond-wizard-demo), imagen `bond-app-runner:p6`.
- El `[UI-05]` errordo ya fue borrado por API durante el diagnóstico; `[P5]` failed queda como caso de prueba de borrado por UI.
