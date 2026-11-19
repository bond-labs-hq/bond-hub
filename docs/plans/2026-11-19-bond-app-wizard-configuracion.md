---
name: "2026-11-19-bond-app-wizard-configuracion"
description: "Estado de configuración del orquestador y asistente de primera configuración en la UI: elegir agentes, dejar sus credenciales, conectar GitHub y reconstruir la imagen con la selección; Ajustes muestra y deja editar la configuración existente"
created_at: "2026-11-19T10:20:00Z"
has_completed_all_phases: false
---

# Wizard de configuración y panel «Configuración» permanente

## Source and revision

- Plan identifier: `2026-11-19-bond-app-wizard-configuracion`.
- Source: petición del usuario (2026-11-19): si hay configuración de bond se muestra y se puede cambiar lo que se necesite; si no, seleccionar los agentes a usar, hacer login con cada uno (dejar su token/PAT), conectar proveedores (GitHub; Azure DevOps más adelante) y reconstruir la imagen con todo ello. «Vamos con el wizard y lo validamos todo».
- Reviewed revision: bond-app `main` @ `40bc3bf`.
- Reference repository and branch: `bond-app`, base `main`.
- Design baseline: plan `docs/plans/2026-11-19-bond-app-runner-image-agentes.md` (P1 implementada: `runner/setup.sh`, `versions.env`, manifiesto `/opt/runner-agents`), `app/mods/bond-settings/main.js` (panel Ajustes: sesión de gh, credenciales por agente, rebuild), `src/server/app.ts` (`/settings/credentials`, `/settings/github`, `/system/rebuild`).
- Approval: alcance del wizard aprobado por el usuario el 2026-11-19 («vamos con el wizard»), sobre el borrador v2 presentado en la conversación.

## Goal

Al abrir bond-app sin configurar aparece un asistente: elegir agentes → login/credencial de cada uno → conectar GitHub → reconstruir la imagen con los agentes elegidos. Una vez completado, no vuelve a salir; Ajustes muestra la configuración actual (agentes, credenciales, gh, estado de la imagen) y permite editar cualquiera de sus partes y reabrir el asistente.

## Scope and exclusions

- Cambia: orquestador (endpoint de estado de configuración, selección de agentes y marca `setup_done`; `/system/rebuild` con `agents` si el plan de imagen ya lo permite) y UI (`bond-settings`: vista wizard + panel editable; disparador desde `bond-board`).
- Se mantiene: el panel Ajustes actual como editor de piezas sueltas; inyección de credenciales por stdin (D7/D8); decisiones del plan de imagen (opción A, config horneada, sin volumen de trabajo).
- Excluido: Azure DevOps en runs (solo credencial guardada cuando exista su almacenamiento — fuera también de este plan si no está), Jira, modelos por agente (el modelo sigue siendo del ticket), cambios en `runner/` (los del plan de imagen).
- Añadido tras la validación en vivo del usuario (2026-11-19): fase W-P3, constructor de providers de pi en el paso 2 (decisión `2026-11-19-el-wizard-construye-providers-de-pi…`).

## Verified context

- `bond-settings` ya tiene: bloque de sesión de gh con `gh auth login --web` en tab de herdr y «Usar mi sesión de gh» (`exec`), diálogo de credencial por agente (`PUT /settings/credentials/{agent}`), y diálogo rebuild (`POST /system/rebuild`).
- `SUPPORTED_AGENTS` = pi, claude, codex, opencode, copilot, crush, agy; el script de imagen soporta de momento pi, claude, codex, copilot, agy (decisión D-B del plan de imagen) — el wizard ofrece estos cinco.
- No existe hoy endpoint agregado de «¿está listo el setup?» ni almacén de selección de agentes; `agent_credentials` y `github_credential` sí existen (SQLite).
- El rebuild con selección de agentes es la P2 del plan de imagen (`ARG AGENTS`): este plan la consume; si aún no está aceptada, el paso 4 del wizard se degrada a «rebuild» plano y lo deja anotado en pantalla.

## Decisions, dependencies, and risks

- D-W1: el wizard vive en `bond-settings` (nueva vista), no un mod nuevo: reutiliza gh, credenciales y rebuild sin duplicar (agente propuesto, usuario aprobó el v2, 2026-11-19).
- D-W2: el wizard sale una vez (`setup_done` en el orquestador); si algo se desconfigura, Ajustes lo muestra como pendiente y hay botón «Reabrir asistente» siempre visible (usuario, 2026-11-19).
- D-W3: el wizard ofrece los cinco agentes del script de imagen (pi, claude, codex, copilot, agy); opencode/crush/coding-por-stdin no se eligen aún (coherente con D-B del plan de imagen) (usuario, 2026-11-19).
- D-W4: el login por agente reutiliza el patrón de gh: abrir el CLI del agente en un tab de herdr cuando exista flujo de login, captura/pegado de la config en el diálogo de credencial existente; sin captura automática por ahora (el pegado ya funciona y evitar leer el home del usuario sin pedido explícito) (agente propuesto en v2, usuario aprobó).
- Dependencia suave: paso 4 (imagen con agentes elegidos) — duro si se quiere validar el build real: requiere P2 del plan de imagen aceptada. Sin ella, el paso 4 muestra rebuild plano.
- Riesgo: dos orquestadores/DBs distintas (usuario con `~/.bond-app`) — el estado se guarda en la DB del orquestador, sin tocar ficheros del usuario.

## Phases

### W-P1: Estado de configuración en el orquestador

- Outcome: `GET /api/v1/setup` responde agregado `{ complete, setup_done, agents_selected, agents: [{agent, configured}], github: {configured, login}, image: {present, agents?} }`; `PUT /api/v1/setup` guarda selección de agentes y `setup_done`; sin credenciales ni selección responde `complete: false` con el hueco concreto.
- Owning repository: bond-app.
- Dependencies: ninguna (duela con el plan de imagen vía manifiesto si ya existsiera en la imagen instalada).
- Affected contracts: nuevo par de endpoints `/api/v1/setup`; almacén de clave/valor en settings (tabla nueva o reuso si existe); `/health` y endpoints actuales no cambian.
- Repos: bond-app.
- Acceptance criteria:
  1. Con DB vacía: `complete: false`, `setup_done: false`, todos los agentes `configured: false`.
  2. Al guardar credencial de un agente o la sesión de gh, el agregado lo refleja sin reiniciar.
  3. `PUT /setup` valida `agents_selected` (solo los soportados; desconocido → 400) y persiste; `setup_done` solo via PUT explícito.
  4. Tests unitarios de los dos endpoints y del cálculo de `complete` (cada hueco: gh, cero agentes con credencial, imagen ausente).
- Actions:
  - [x] Implementar almacén y endpoints con validaciones.
  - [x] Tests unitarios; suite completa verde.
  - [x] Presentar evidencia y parar para revisión.
- Verification: `npm run typecheck && npm test`; `curl` manual contra el orquestador de desarrollo (sin secretos en log).
- Risks and recovery: sin migraciones (tabla nueva con `CREATE TABLE IF NOT EXISTS`); recuperación trivial borrando filas de setup.

### W-P2: Wizard en la UI y «Configuración» editable permanente

- Outcome: al cargar el tablero, si `GET /setup` dice `!complete && !setup_done`, se abre el overlay del asistente con 4 pasos (1 agentes, 2 credenciales por agente elegido, 3 GitHub, 4 imagen/rebuild + Finalizar). Al finalizar, `setup_done` y no vuelve a molestar. En Ajustes, panel «Configuración» que muestra el estado (agentes elegidos, con credencial, gh, imagen) con edición de cada pieza y botón «Reabrir asistente».
- Owning repository: bond-app.
- Dependencies: W-P1.
- Affected contracts: vista `view: "wizard"` en `bond-settings` (props `step`), uso de `GET/PUT /setup` desde los mods, disparador en `bond-board` al cargar (una vez por sesión), sin cambios en endpoints.
- Repos: bond-app.
- Acceptance criteria:
  1. `!complete && !setup_done` → overlay del wizard al cargar el tablero; con `setup_done` no aparece; Esc lo cierra sin perder pasos hechos (reabrible desde Ajustes).
  2. Paso 1: multiselección de los cinco agentes; la selección se ve reflejada en `GET /setup`.
  3. Paso 2: por cada agente elegido, entrada con estado («sin credencial»/«credencial · fecha») y diálogo de credencial existente; «Finalizar» exige al menos un agente con credencial.
  4. Paso 3: bloque gh actual funcional tal cual (Iniciar sesión / Usar mi sesión de gh).
  5. Paso 4: muestra estado de imagen y ofrece rebuild (con selección de agentes si el plan de imagen ya lo soporta; si no, rebuild plano anotado); «Finalizar» hace `PUT /setup {setup_done:true}` y cierra.
  6. Prueba manual validada con el usuario sobre una DB desechable (`--data-dir` temporal): flujo completo visible y reversible.
- Actions:
  - [ ] Implementar la vista wizard y sus pasos reutilizando los componentes de bond-settings.
  - [ ] Disparador desde bond-board + panel «Configuración» con «Reabrir asistente».
  - [ ] Tests de spec (`herdr-app check` con estado forzado) y actualización de `mods.test.ts`.
  - [ ] Validar en vivo con el usuario (DB desechable y luego la suya) y presentar evidencia.
- Verification: `npm run typecheck && npm test && npm run test:ui`; `herdr-app check` de todos los mods; demostración manual con `bond-app start --data-dir` temporal delante del usuario.
- Risks and recovery: no romper el layout actual — el wizard es overlay, nunca cambio de layout; si molesta, `setup_done` lo calla y se reabre desde Ajustes.

### W-P3: Constructor de providers de pi en el paso 2 del wizard

- Outcome: en el paso 2, la entrada de pi ofrece «modelo local / OpenAI-compatible» con cuatro campos — nombre del provider, base URL, API key (opcional) y modelos (ids, uno por línea) — y el wizard construye la entrada `providers.<nombre>` de `models.json` (`api: "openai-completions"`, `cost` a 0, `input: ["text","image"]`, `contextWindow` 131072, `maxTokens` 8192) y la guarda con `PUT /settings/credentials/pi`. Se conserva un «modo avanzado» con el pegado del JSON completo. Validación de campos: nombre sin espacios, URL http(s) (se sugiere `/v1` si falta), al menos un modelo.
- Owning repository: bond-app.
- Dependencies: W-P1, W-P2.
- Affected contracts: sin cambios de API (el builder produce el documento que ya acepta `PUT /settings/credentials/pi`); solo UI de `bond-settings` y helpers.
- Repos: bond-app.
- Acceptance criteria:
  1. Con nombre+URL+un modelo se guarda un `models.json` válido cuyo provider coincide con el esquema de pi (comprobado parseando el documento enviado).
  2. API key vacía → campo `apiKey` ausente del JSON, no vacío.
  3. Varios modelos por línea → todos en `models[]`.
  4. El modo avanzado sigue permitiendo pegar JSON completo y sigue rechazando JSON inválido.
  5. Validación en vivo del usuario con un provider LAN real o fingido (URL inalcanzable vale: se guarda sin llamar a la red).
- Actions:
  - [ ] Implementar el formulario y el builder en bond-settings (paso 2 del wizard y panel Configuración).
  - [ ] Tests de spec con estado forzado; suite verde.
  - [ ] Validar en vivo con el usuario y presentar evidencia.
- Verification: `npm run typecheck && npm test && npm run test:ui`; `herdr-app check` de todos los mods; demo manual sobre la DB desechable.
- Risks and recovery: el esquema de pi puede crecer; el builder emite solo el mínimo estable y el modo avanzado cubre el resto.

### W-P4: Multiselector de modelos cargado del provider y modelo de sugerencias

- Outcome: en el formulario de pi, al indicar la base URL el orquestador lista los modelos del provider (`POST /api/v1/setup/models` con `base_url` y `api_key` opcional: proxy `GET {base}/models`, timeout ~5 s, respuesta `{models: string[]}` saneada; la clave nunca al log) y el wizard muestra una lista con checkboxes (estado cargando; si falla la red, aviso y se puede escribir a mano). Entre los modelos marcados, uno puede elegirse «para sugerencias» —propuesto por heurística (free → nombre barato tipo flash/mini/small/nano/0.6b → primero)— con opción «sin sugerencias». La elección viaja en `PUT /api/v1/setup` (`suggestions_model`) y el orquestador la aplica por run escribiendo `~/.pi/agent/supi/config.json` (`promptSuggestions.model`) junto al `models.json`.
- Owning repository: bond-app.
- Dependencies: W-P3.
- Affected contracts: `POST /api/v1/setup/models` (nuevo), `PUT /api/v1/setup` acepta `suggestions_model` (string o null, debe estar entre los del provider — validación laxa: se guarda y se ignora si luego no existe), inyección por run de supi config. La instalación del paquete supi (`npm:@mrclrchtr/supi-prompt-suggestions@11.0.1`) corresponde a `runner/setup.sh` — se anota para la P2 del plan de imagen, no se toca aquí.
- Repos: bond-app.
- Acceptance criteria:
  1. Con una URL alcanzable (endpoint falso local con lista), el multiselector muestra los ids; con URL inalcanzable, aviso y entrada manual sigue operativa.
  2. Solo se construyen en el `models.json` los modelos marcados.
  3. La heurística propone un modelo pequeño cuando lo hay; «sin sugerencias» guarda null.
  4. `suggestions_model` persiste en `GET /setup` y el run inyecta `supi/config.json` con ese modelo (test unit de la inyección con mapeo de credenciales).
  5. Validación en vivo del usuario con un provider real o un stub local.
- Actions:
  - [ ] Endpoint proxy de lista de modelos con timeout y saneado.
  - [ ] Multiselector + selección de sugerencias en el formulario de pi.
  - [ ] Persistencia (`setup` state) e inyección supi por run; tests de todo; suite verde.
  - [ ] Validar en vivo con el usuario y presentar evidencia.
- Verification: `npm run typecheck && npm test && npm run test:ui`; `herdr-app check` de todos los mods; stub local de `/v1/models` para la demo.
- Risks and recovery: providers sin endpoint `/models` → siempre queda la entrada manual; el paquete supi puede no estar en la imagen hasta la P2 del plan de imagen (sugerencias inactivas aunque el config exista — se avisa en el paso 2).

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| W-P1 | implemented | passed | pending | rama `plan/bond-app-wizard-configuracion-p1`, `40281a9` en bond-app `main`; run `docs/decisions/runs/2026-11-19-kevin-use-the-plan-execute-skill-to-implement-2.md`; verificado en `main`: `npm test` 239/239 (2026-11-19) |
| W-P2 | implemented | passed | pending | rama `plan/bond-app-wizard-configuracion-p2`, `5fde972` en bond-app `main`; run `docs/decisions/runs/2026-11-19-kevin-use-the-plan-execute-skill-to-implement-3.md`; verificado en `main`: typecheck OK, `npm test` 239/239, `test:ui` 53/53 (2026-11-19). Validación en vivo detecta el problema del JSON de pi → W-P3 |
| W-P3 | implemented | passed | pending | rama `plan/bond-app-wizard-configuracion-p3`, `eec2202` en bond-app `main`; run `docs/decisions/runs/2026-11-19-kevin-use-the-plan-execute-skill-to-implement-4.md`; verificado en `main`: `npm test` 246/246, `test:ui` 54/54, `herdr-app check` 6/6 (2026-11-19). Criterio 5 (validación en vivo con el usuario) pendiente de la demo en curso |
| W-P4 | implemented | passed | pending | rama `plan/bond-app-wizard-configuracion-p4`, `0cc399c` en bond-app `main`; run `docs/decisions/runs/2026-11-19-kevin-use-the-plan-execute-skill-to-implement-5.md`; verificado en `main`: `npm test` 259/259, `test:ui` 55/55, `herdr-app check` 6/6 (2026-11-19). Pendiente validación en vivo del usuario (criterio 5) y del resto del wizard |

## Next step

Revalidar el wizard en vivo con el usuario (W-P3 criterio 5 y W-P4 criterio 5) sobre la DB desechable — instalado y recargado con `0cc399c`. Después: aceptar P2 del plan de imagen (`docs/plans/2026-11-19-bond-app-runner-image-agentes.md`), que además deberá instalar el paquete supi (`npm:@mrclrchtr/supi-prompt-suggestions@11.0.1`) en `runner/setup.sh` para que las sugerencias funcionen de verdad en los runs.

## Evidence and tracking

- Decisiones D-W1..D-W4 de este plan en la memoria de decisiones del hub al guardar la aprobación.
- Ejecución en curso: rama vertical `plan/bond-app-wizard-configuracion-p1` (bond team, hub).
