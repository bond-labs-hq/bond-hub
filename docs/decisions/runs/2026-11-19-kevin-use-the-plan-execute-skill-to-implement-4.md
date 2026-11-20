---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-wizard-configuracion-p3"
base: "main@5fde972"
orchestrator: "pi"
started_at: "2026-11-19T11:10:41Z"
finished_at: "2026-11-19T11:21:41Z"
status: "reported"
commits:
  - "eec2202 feat(ui): el asistente construye el models.json de pi (W-P3)"
decisions:
  - "2026-11-19-el-wizard-construye-el-models-json-de-pi-nadie-escribe-json-a-mano"
---

## Request

**2026-11-19T11:10:41Z**

Use the plan-execute skill to implement only W-P3 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-19-bond-app-wizard-configuracion.md (bond-app revision 5fde972). The user rejected asking users to hand-write pi models.json: the wizard must ask provider name, base URL, optional API key and model ids (one per line) and build the providers entry itself; keep an advanced raw-JSON mode. This is a linked worktree: treat the plan file as read-only and report progress in your answer. If all of the phase's verification passes (typecheck, npm test, npm run test:ui, herdr-app check on every mod), I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-wizard-configuracion-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe W-P3 — Constructor de providers de pi (wizard de configuración)

## Fuente y alcance
- Plan `2026-11-19-bond-app-wizard-configuracion`, fase **W-P3**, revisada sobre `5fde972`. Worktree vinculado (`plan/bond-app-wizard-configuracion-p3`, repos `repos/bond-app` — el plan dice `Repos: bond-app` ✓); **plan tratado como de solo lectura**, progreso reportado aquí.
- Autorización del usuario: implementar solo W-P3 (rechazo explícito a escribir `models.json` a mano; builder con nombre + base URL + API key opcional + modelos por línea; conservar modo avanzado) y **un commit** con el mensaje recomendado. Sin push, sin PR, sin otra fase. Dependencias W-P1/W-P2 implementadas en la rama.

## Cambios (commit `eec2202`)
- **`app/mods/bond-settings/pi-models.js`** (nuevo, JS puro): `buildPiModelsDoc` monta `providers.<nombre>` con `api: "openai-completions"`, `cost` a 0 (4 campos), `input: ["text","image"]`, `contextWindow: 131072`, `maxTokens: 8192` + `$schema`; `normalizeBaseUrl` (http(s) obligatorio, añade `/v1` solo si no hay ruta, respeta rutas propias); `parseModelIds` (recorta, quita vacías, deduplica); `validateConfigJson`. API key vacía → campo `apiKey` **ausente**.
- **`app/mods/bond-settings/main.js`**: el diálogo de credencial de **pi** arranca en el formulario «modelo local / OpenAI-compatible» (compartido por el paso 2 del wizard y el panel Configuración, que abren este mismo diálogo); toggle «Modo avanzado: pegar JSON» ↔ «Usar el formulario» (los demás agentes no cambian); `saveCredential` pasa por el builder para pi y **rechaza JSON inválido antes de guardar** en el modo pegado; guardar no toca la red; el paso 2 del wizard avisa de la novedad.
- **Tests**: `tests/unit/pi-models-builder.test.ts` (7 tests: documento enviado parseado y verificado contra el esquema documentado de pi —criterios 1–3—, validaciones en vivo) y spec en `tests/ui/mods.test.ts` (render de ambos modos del diálogo, claude sin builder, cableado del guardado).
- **`docs/decisions/2026-11-19-el-wizard-construye-el-models-json-de-pi-nadie-escribe-json-a-mano.md`**: decisión del usuario registrada en la memoria del repo (aceptada, con sus palabras) y commiteada en la rama, con trailer `Decision:` en el commit.

## Verificación (todo sobre el árbol final)
| Check | Resultado |
| --- | --- |
| `npm run typecheck` | OK (requirió `npm ci --ignore-scripts` en el worktree, el comando de AGENTS.md) |
| `npm test` | **246/246** (239 previos + 7 nuevos) |
| `npm run test:ui` | **54/54** (53 previos + 1 nuevo), incluido el test W-P2 intacto |
| `herdr-app check` de los 6 mods (`bond-agents/board/settings/status/tabs/titlebar`) | todos OK |

## Criterios de aceptación
| Criterio | Estado | Evidencia |
| --- | --- | --- |
| 1. Documento válido cuyo provider coincide con el esquema de pi | verificado | unit: `JSON.parse` del `configJson` enviado + validación de campos del esquema de pi |
| 2. API key vacía → `apiKey` ausente | verificado | unit con `''`/espacios/`undefined` |
| 3. Varios modelos → todos en `models[]` | verificado | unit (ordena, deduplica, quita vacías) |
| 4. Modo avanzado pega JSON completo y rechaza inválido | verificado | unit `validateConfigJson` + spec de ambos modos + aserción de cableado en `saveCredential` |
| 5. Validación en vivo del usuario (URL inalcanzable vale) | **no ejecutado** | requiere demo contigo sobre la DB desechable (`bond-app start --data-dir`); el guardado no llama a la red (aserción en el spec) |

## Riesgos y pendientes
- El pegado JSON de los **demás agentes** ahora también valida JSON (antes se guardaba cualquier texto); coherente con `setup.sh` (todas las configs son JSON), pero es un pequeño endurecimiento de comportamiento.
- `/v1` se añade solo cuando la URL no trae ruta; rutas como `/openai` se respetan.
- Esquema de pi: el builder emite el mínimo estable; el modo avanzado cubre el resto (riesgo ya anotado en el plan).
- Criterio 5 y revisión de W-P2/W-P1 siguen pendientes de tu validación; el commit no la implica.

## Progreso del plan (read-only — para cuando lo apruebes)
`W-P3 | implemented | passed (criterios 1–4; 5 pendiente de demo) | pending | rama plan/bond-app-wizard-configuracion-p3, eec2202; typecheck OK, npm test 246/246, test:ui 54/54, herdr-app check 6/6 (2026-11-19); decisión docs/decisions/2026-11-19-el-wizard-construye-el-models-json-de-pi-nadie-escribe-json-a-mano.md`

**Commit: `eec2202`** — `feat(ui): el asistente construye el models.json de pi (W-P3)`, árbol limpio, sin push.

Siguiente paso recomendado: **validación en vivo del criterio 5** — lanzar el wizard sobre una DB desechable (`bond-app start --data-dir` temporal) y guardar un provider con URL LAN o inalcanzable; es el único criterio sin evidencia y el que cierra la revisión de W-P2+W-P3. Alternativas: «revisar el diff de eec2202 y pedir cambios» o «parar».
