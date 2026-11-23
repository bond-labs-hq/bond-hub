---
name: "bond-app-agentes-modos-view"
description: "Panel Agentes con un único estado de vista coherente por run (pestañas o paneles), reconciliado en cada refresco, sin terminales duplicados ni overlays huérfanos"
created_at: "2026-11-23T11:45:39Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-23T12:10:00Z"
---

# Panel Agentes: modos de vista PESTAÑAS/PANELES con reconciliación idempotente

## Fuente y revisión

- Identificador del plan: `bond-app-agentes-modos-view`.
- Fuente: conversación del 2026-11-23 tras probar el chip PESTAÑAS/PANELES: al desactivar el modo paneles la vista queda sucia y en modo paneles se ven terminales duplicados (capturas del usuario: `/tmp/pi-clipboard-d49678ea-*.png`, `/tmp/pi-clipboard-0fd3fbf5-*.png`).
- Revisión revisada: bond-app `main` (`713acc5`), hub `main`.
- Repositorio y rama de referencia: hub `bond-hub`, rama `main`; el trabajo va en el repo `bond-app`, rama `main`.
- Base del diseño: plan `delegates-hc-bond-app` (P4: endpoint `/runs/:id/terminals` y panel Agentes), decisiones D-BB y D-CC. La primitiva de composición usada es la documentada por herdr-app: bloques de layout `{"terminal": "<máquina>/<terminal>"}` con hot reload del fichero de layout, más `terminal.keep` / `terminal.park` / `pane.focus`.
- Aprobación: contenido y destino aprobados explícitamente por el usuario el 2026-11-23 («haz un plan para solucionarlo y pásale a agy el encargo», y pregunta posterior dando por hecho la delegación en agy).

## Objetivo

El panel Agentes de bond-app mantiene por cada run exactamente una capa de visualización según su modo (PESTAÑAS por defecto, PANELES opcional), reconciliada de forma idempotente en cada refresco: sin terminales duplicados, sin overlays huérfanos y con el fichero de layout volviendo a su estado limpio cuando el modo se desactiva o el run termina.

## Alcance y exclusiones

Cambia: `app/mods/bond-agents/main.js` (lógica de modos y reconciliación), y si hiciera falta `tests/ui/mods.test.ts`.

Se conserva: el endpoint `/runs/:id/terminals`, el chip por run, el límite de 4 paneles, las escrituras del layout guardadas con `writeTextFile(path, texto, esperado)`, y todo lo ajeno al mod (tablero, título, settings).

Excluido: tocar el layout instalado a mano desde otros mods; cambiar `src/server` o el orquestador; cerrar ventanas de peek ajenas al mod (herdr-app no lo expone); rediseñar el panel.

## Contexto verificado

- Observado: en modo PANELES el mismo delegado aparece a la vez como pestaña kept (creada antes de activar paneles), como bloque del layout y a veces en una ventana peek abierta por «Sincronizar Terminal» (los controles `+ ∨ ×` de las capturas son el peek de herdr-app). Al desactivar el modo quedan restos porque la limpieza solo ocurre en la transición, no en el refresco.
- Observado: el fichero `~/.config/herdr-app/layouts/bond.json` en disco solo difiere en el bloque `bond-runterm` respecto del instalado; el título no se rompe en el layout — lo que lo tapa es el peek.
- El mod (`app/mods/bond-agents/main.js`) tiene hoy: `autoMirror` (Map addr→runId) alimentado solo por su auto-keep; `terminal.park` solo al pasar a paneles; `terminal.peek` en `focusAgent` cuando la dirección no está kept; `applyPanelLayout()` reescribe el bloque `bond-runterm` (máx 4) en el host `console` del layout compartido `bond.agents.panels`.
- herdr-app expone a los mods: `panes()`, `terminals()`, `focused()`, `run("terminal.keep"|"terminal.park"|"terminal.peek"|"pane.focus", …)`, `shared`/`setShared`, `readTextFile`/`writeTextFile` con guard, `appHome()`, `shared("layout")`.
- Comandos del repo (bond-app): `npm run test:ui` (56 tests), `herdr-app check app/mods/bond-agents`; la instalación del mod la hace el coordinador con `npm run app:install -- --force` (el agent NO instala).

## Decisiones, dependencias y riesgos

- C1 (aprobada con el plan): un único reconciliador idempotente por run se ejecuta en cada refresco y deja la vista en el estado exacto del modo, no solo en la transición.
- C2 PESTAÑAS: delegado = una pestaña vía `terminal.keep place:tab`; sin bloque `bond-runterm` en el layout; el orquestador (`/t1`) no se duplica.
- C3 PANELES: un bloque de layout por terminal vivo del run (máx 4, orquestador primero); se aparcan con `terminal.park` todos los panes kept de ese run, incluidos direcciones no creadas por el mod que `panes()` muestre del prefijo de la máquina del run.
- C4 (propuesta): el mod deja de usar `terminal.peek` para delegados — «Sincronizar Terminal» hace keep+`pane.focus` en PESTAÑAS y `pane.focus` del bloque en PANELES. Elimina la fuente de overlays huérfanos.
- C5: cuando el run deja de estar vivo o pierde el modo, el reconciliador aparca sus terminales y quita el bloque; el layout queda byte a byte como el instalado.
- C6: escrituras del layout solo cuando el contenido parseado cambia, con `writeTextFile` guardado; si el guard falla, reintento en el siguiente refresco sin acumular basura.
- C7 (aprobada por el usuario el 2026-11-23): el panel Agentes solo considera agentes los terminales cuyo programa detectado por hc es un agente de código conocido (pi, antigravity/agy, claude, codex, copilot, opencode, gemini…). Un dev-server (`npm`, `node`) o una shell (`zsh`, `bash`) NO cuentan como agente: no entran en «N activos», ni como fila, ni como bloque en PANELES.
- C8 (aprobada por el usuario el 2026-11-23): el reconciliador también retira panes/pestañas espejados por el mod que ya no pertenecen a la vista actual (terminal muerta o de un run terminado), y la propiedad de espejados (`autoMirror`) sobrevive a recargas del mod (persistida en `shared`), para poder aparcar lo espejado antes de una recarga.
- C9 (aprobada por el usuario el 2026-11-23): la barra de título del layout (`titlebar`, `px 44` en `layouts/bond.json`, mod `bond-titlebar`) debe conservar su altura de 44 px; diagnosticar por qué se ve alta (~90 px en captura del 2026-11-23) y arreglar si la causa es nuestra (mod o layout); si es causa de herdr-app (p. ej. actualización 0.1.17), documentarlo en la evidencia.
- Riesgo: `terminal.park` de direcciones que el usuario mantém abiertas a propósito en otro contexto — acotado a terminales cuya máquina es la del run. Recuperación: volver a PESTAÑAS re-keep según el auto-keep.

## Fases

### P1: Reconciliador de modos en el panel Agentes

- Resultado: alternar PESTAÑAS↔PANELES (y que el run termine) deja siempre la vista exacta del modo sin duplicados ni restos; el tablero nunca queda tapado por restos del mod.
- Repositorio: `bond-app`.
- Dependencias: ninguna (plan `delegates-hc-bond-app` ya integrado).
- Contratos afectados: comportamiento visible del mod `bond-agents` (C1–C6).
- Repos: bond-app
- Criterios de aceptación:
  - PESTAÑAS: los delegados del run seleccionado aparecen como pestañas y NO hay `bond-runterm` en `~/.config/herdr-app/layouts/bond.json`.
  - PANELES: aparecen los bloques del layout (máx 4, sin repetir ninguno) y NINGÚN pane/pestaña kept del run queda en pantalla.
  - Transiciones en ambos sentidos y varias veces seguidas: estado final idéntico cada vez (idempotencia).
  - Desactivar el modo o terminar el run: fichero de layout igual que el instalado por bond-app (comprobable con `diff` semántico) y sin panes kept del run.
  - `herdr-app check app/mods/bond-agents` pasa; `npm run test:ui` pasa; tests nuevos cubren la lógica pura del reconciliador (cálculo de acciones desde modo+terminales+panes).
- Acciones:
  - [ ] Refactorizar `app/mods/bond-agents/main.js`: función pura `planViewActions(mode, terminals, keptAddrs)` → acciones keep/park/paneles; el tick la aplica (C1–C3, C5).
  - [ ] Retirar `terminal.peek` del flujo de delegados (C4).
  - [ ] Tests en `tests/ui/mods.test.ts` de la lógica pura.
  - [ ] Registrar resultados reales de `herdr-app check` y `npm run test:ui` en la evidencia.
  - [ ] Presentar evidencia y parar para revisión (la instalación del mod y la prueba e2e visual las hacen coordinador/usuario).
- Verificación: en `/home/jose/gitrepos/bond-app`: `herdr-app check app/mods/bond-agents` y `npm run test:ui` (56+ tests). E2e visual: con un run vivo, PESTAÑAS→PANELES→PESTAÑAS→apagar modo; sin duplicados y layout limpio.
- Riesgos y recuperación: si `terminal.park` de direcciones ajenas al mod molestara, limitar la limpieza a las direcciones ya vistas por el mod en ese run.

### P2: solo agentes en el panel, sin restos de runs muertos, título en su alto

- Resultado: el panel cuenta y espeja solo agentes de código (un dev-server `npm` deja de aparecer como delegado); los terminales espejados de runs terminados o terminales muertas se aparcan solos aunque el mod se haya recargado; la barra de título vuelve a 44 px o queda documentado que la causa es de herdr-app.
- Repositorio: `bond-app`.
- Dependencias: P1 integrada (`f4f30e6`).
- Contratos afectados: C7, C8, C9.
- Repos: bond-app
- Criterios de aceptación:
  - Con un terminal hc de agente `npm`/`node`/`zsh`/`bash` viva en el run, el panel no la lista, no la cuenta en «N activos» y PANELES no le crea bloque; los agentes reales (bond/pi/agy/claude/…) siguen apareciendo.
  - Un espejado hecho por el mod antes de una recarga (p. ej. pestaña de una terminal ya muerta) se aparca en el siguiente refresco; `autoMirror` persiste en `shared`.
  - La barra de título mide 44 px según layout (o la evidencia explica la causa externa).
  - `herdr-app check app/mods/bond-agents` y `npm run test:ui` pasan; tests nuevos de la clasificación de agentes (C7) y de la purga de restos (C8).
- Acciones:
  - [ ] Lista de programas-agente reconocidos + filtro en el modelo de terminales del panel (C7).
  - [ ] Persistir `autoMirror` en `shared` y purgar espejados huérfanos/muertos en `reconcileView` (C8).
  - [ ] Diagnóstico y (si es nuestro) arreglo del alto del título (C9).
  - [ ] Tests en `tests/ui/mods.test.ts`; registrar evidencia literal de check y test:ui.
- Verificación: en `/home/jose/gitrepos/bond-app`: `herdr-app check app/mods/bond-agents`, `npm run test:ui`. E2e visual a cargo del coordinador/usuario.
- Riesgos y recuperación: no aparcar terminales que el usuario mantiene vivas a propósito — la purga solo afecta a espejados registrados por el mod o a terminales `state != live` de máquinas de run.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | agy (dev-agy-1): `herdr-app check` ✓, `npm run test:ui` 67/67 ✓ (coordinador replicó); diffs solo en main.js y mods.test.ts; desplegado con app:install --force |
| P2 | implemented | passed | pending | claude (dev-claude-1): `herdr-app check` ✓, `npm run test:ui` 77/77 ✓ (coordinador replicó); diff solo en bond-agents/*.js y mods.test.ts; desplegado; C9: causa probable KWin/Wayland (doble barra), no nuestro código |

## Próximo paso

Ejecutar P1 en el repo `bond-app` (delegado agy): es la única fase y no tiene dependencias. Respuesta corta válida: «ejecuta P1». Alternativa: «parar».

## Evidencia y seguimiento

- Encargo y resultado del delegado: `hc` terminal `dev-agy-1` en el host (se enlazará aquí al recoger el informe).
- Sin issues remotas para este plan.
