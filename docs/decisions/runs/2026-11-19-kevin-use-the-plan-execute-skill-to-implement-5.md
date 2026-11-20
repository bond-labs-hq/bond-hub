---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-wizard-configuracion-p4"
base: "main@eec2202"
orchestrator: "pi"
started_at: "2026-11-19T11:40:45Z"
finished_at: "2026-11-19T12:01:41Z"
status: "reported"
commits:
  - "0cc399c feat: multiselector de modelos del provider y de sugerencias (W-P4)"
decisions:
  - "2026-11-19-w-p4-listado-de-modelos-proxy-del-orquestador-y-modelo-de-sugerencias-supi"
---

## Request

**2026-11-19T11:40:45Z**

Use the plan-execute skill to implement only W-P4 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-19-bond-app-wizard-configuracion.md (bond-app revision eec2202). Key user requirement: never make the user type model ids; the provider's GET {base}/models is proxied by the orchestrator and rendered as a checkbox multiselector; plus a bond-setup-style suggestion model (heuristic free/cheap/first, or none) persisted in setup state and injected per run as ~/.pi/agent/supi/config.json. Do not modify runner/ (supi package install belongs to the image plan). This is a linked worktree: treat the plan file as read-only and report progress in your answer. If all of the phase's verification passes (typecheck, npm test, npm run test:ui, herdr-app check on every mod), I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-wizard-configuracion-p4 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

## W-P4 completada — commit `0cc399c` en `plan/bond-app-wizard-configuracion-p4` (sobre `eec2202`)

### Qué cambió

**Orquestador (backend)**
- `src/core/setup.ts` — nuevo proxy: `listProviderModels()` hace `GET {base}/models` (timeout 5 s, respuesta saneada: dedupe, ids no vacíos desde `data[]`/`models[]`/array); `normalizeProviderBase()` (espejo del builder: `/v1` si no hay ruta); `ProviderModelsError` con mensajes que **no contienen la clave ni la URL**.
- `src/server/app.ts` — `POST /api/v1/setup/models {base_url, api_key?}` → `{models}` o 502 con mensaje corto; `PUT /api/v1/setup` acepta `suggestions_model` (string o null, validación laxa; `''` = «sin sugerencias»; no-string → 400 sin guardar).
- `src/db/settings-repo.ts` + `src/types.ts` — `suggestions_model` en el estado del wizard (tabla `app_settings`, JSON para distinguir null de string; corrupción → null).
- `src/core/orchestrator.ts` — `injectCredentials()` escribe además `~/.pi/agent/supi/config.json` (`{promptSuggestions:{model}}`) por stdin —como las credenciales— cuando hay modelo guardado y `pi` está en el run, respetando la home del agente hub. **`runner/` sin tocar.**

**UI (`app/mods/bond-settings/`)**
- Botón «Cargar del provider» en el formulario de pi → lista de **checkboxes** (el textarea sigue siendo la fuente de verdad; marcar/desmarcar añade/quita la línea). Fallo de red = aviso (`pi-list-error`) y la entrada manual sigue operativa.
- Selector «modelo para sugerencias» **solo entre los marcados**: heurística gratis `:free` → barato (flash/mini/small/nano/0.6b…) → primero, marcado «· sugerido», con opción «sin sugerencias». La elección viaja con `PUT /setup` alGuardar; «Renovar» sin tocar el selector no borra la guardada.
- Aviso en pantalla: supi aún no está en la imagen (P2 del plan de la imagen, pendiente) → elección guardada e inactiva.

**Otros**: tests nuevos (proxy contra stub OpenAI-compatible —saneado, Bearer, timeout, no-JSON, 5xx, sin eco de la clave—, heurística, toggle, inyección supi por run, specs UI con `herdr-app`), README al día, decisión registrada en memoria. El spec de W-P1 que comparaba el agregado completo y una frase del spec de W-P3 se actualizaron al contrato ampliado (el texto «no se comprueba la red: se guarda tal cual» sigue cierto para *Guardar* y se restauró).

### Chequeos (todos sobre el árbol final)
- `npm run typecheck` — OK
- `npm test` — **259/259** (antes 246)
- `npm run test:ui` — **55/55**
- `herdr-app check` — **pass en los 6 mods** (bond-agents, bond-board, bond-settings, bond-status, bond-tabs, bond-titlebar)

### Criterios de aceptación
1. ✔ Multiselector alimentado por el proxy (nunca se teclea un id si el provider responde); 2 ✔ solo los marcados entran en models.json (textarea = fuente de verdad, verificado con el builder); 3 ✔ heurística + persistencia en el estado (`suggestions_model`); 4 ✔ inyección por run como `~/.pi/agent/supi/config.json`; 5 ✔ fallo de red → aviso + entrada manual; 6 ✔ sin tecleo de ids con provider alcanzable.

### Riesgos
- **supi no está aún en la imagen** (P2 del plan de la imagen, no aceptada): el fichero se escribe pero es inerte hasta entonces; anotado en UI y README. Queda por confirmar que supi lee esa ruta de config.
- La heurística «barato» es por nombre (flash/mini/…): puede proponer mal en providers con nombres raros — por eso siempre se puede cambiar o elegir «sin sugerencias».
- `POST /setup/models` reenvía la clave al base URL que indique el cliente (igual que las credenciales que guarda): mismo modelo de amenazas de siempre (un solo usuario, D18).

Siguiente paso recomendado: revisar/aceptar esta fase del plan y, si encaja, continuar con la P2 del plan de la imagen (instalar supi) para activar las sugerencias. Responde «continuar» para eso o «parar» si prefieres revisar antes.
