---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-wizard-configuracion-p2"
base: "main@40281a9"
orchestrator: "pi"
started_at: "2026-11-19T10:18:38Z"
finished_at: "2026-11-19T10:53:58Z"
status: "reported"
commits:
  - "5fde972 feat(ui): asistente de configuración de primer arranque con cuatro pasos (W-P2)"
decisions:
  - "2026-11-19-wizard-w-p2-paso-4-con-rebuild-plano-hasta-aceptar-la-p2-del-plan-de-imagen"
---

## Request

**2026-11-19T10:18:38Z**

Use the plan-execute skill to implement only W-P2 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-19-bond-app-wizard-configuracion.md (bond-app revision 40281a9, endpoints GET/PUT /api/v1/setup ya en main). Extraes de W-P1 lo que necesites del código en main. Note: for step 4 of the wizard, POST /system/rebuild does not accept an agents list yet (that is the image plan's P2, not accepted); render a plain rebuild with an on-screen note, as the plan's dependency says. This is a linked worktree: treat the plan file as read-only and report progress in your answer. If all of the phase's verification passes (typecheck, npm test, npm run test:ui, herdr-app check on every mod), I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-wizard-configuracion-p2 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

Commit creado: **`5fde972`** en `plan/bond-app-wizard-configuracion-p2`. No se ha hecho push, ni PR, ni fase siguiente.

## Informe W-P2

### Cambios
| Fichero | Qué |
|---|---|
| `app/mods/bond-settings/main.js` | Vista `"wizard"` (overlay, D-W1): paso 1 multiselección de los 5 agentes (cada clic guarda con `PUT /setup`), paso 2 credenciales por agente elegido (reutiliza el diálogo existente; avisa si nadie tiene credencial), paso 3 el bloque gh tal cual, paso 4 estado de la imagen + **rebuild plano anotado** («el orquestador aún no acepta la lista de agentes: P2 del plan de la imagen»). «Finalizar» escribe `setup_done` solo vía ese PUT y cierra; Esc no pierde nada. Panel: sección «Configuración» (GET /setup: huecos concretos, agentes con estado, asistente terminado/sin terminar) con «Reabrir asistente» siempre visible (D-W2). |
| `app/mods/bond-board/model.js` | `needsWizard(state)`: solo `complete === false && setup_done === false`. |
| `app/mods/bond-board/main.js` | `checkSetup(cx)` al cargar: una vez por sesión, si toca, abre el overlay `bond-settings` con `{ view: "wizard", step: 1 }`. |
| `tests/ui/mods.test.ts` | Unit tests de `needsWizard`; spec nuevo con render checks de los 4 pasos (estado forzado: selección marcada, «credencial · anthropic · fecha», aviso de finalizar sin credencial, nota del rebuild plano, manifiesto de la imagen) y del panel pendiente/completo; los specs del board silencian `checkSetup` como ya hacían con `refresh`. |
| `README.md` | Sección «Asistente de configuración (W-P2)» y descripción de `bond-settings` actualizada. |
| `docs/decisions/…rebuild-plano….md` | Decisión registrada en bond (accept­ed, con tu aprobación citada), commiteada en esta rama. |

### Comprobaciones
- `npm run typecheck` ✅
- `npm test`: 239 pass / 0 fail ✅
- `npm run test:ui`: 53 pass / 0 fail ✅ (incluye `herdr-app check` de todos los mods)
- `herdr-app check` explícito de los 6 mods `bond-*`: todos «check passed» ✅
- Integration: no ejecutada (no toca código de `src/`; sin cambios de servidor)

### Criterios de aceptación
1. **Aparece en primer arranque** (`!complete && !setup_done`), una vez por sesión; con `setup_done` no vuelve ✅
2. **Paso 1**: guarda con cada clic, GET /setup refleja la selección (los guardados vienen marcados) ✅
3. **Paso 2**: no deja colar «Finalizar» sin ninguna credencial, con aviso en pantalla ✅
4. **Paso 3**: bloque gh actual, sin cambios ✅
5. **`setup_done`** solo con el PUT explícito de «Finalizar»; **rebuild plano con nota en pantalla** (P2 del plan de imagen no aceptada; al aceptarse solo cambia el body de `wizRebuild`) ✅
6. Panel «Configuración» con estado y «Reabrir asistente» siempre ✅
7. Esc cierra sin perder estado (todo vive en el orquestador) ✅

### Riesgos / pendientes
- El rebuild del paso 4 es plano: reconstruye con los agentes fijos del script, no con la selección — anotado en pantalla y como consecuencia de la decisión registrada.
- El disparador solo se evalúa al cargar el tablero (comportamiento intencionado: una vez por sesión).
- `herdr-app check` valida el render con estado forzado; el comportamiento de clic (PUT por clic) no se puede simular sin ventana — verificado por código y tipos.

**Siguiente paso recomendado**: revisar/aceptar W-P2 (p. ej. abrir el panel Ajustes en tu herdr-app y reabrir el asistente para verlo en vivo). Si lo das por bueno, «prepara push y PR de esta rama»; o paramos aquí.
