---
name: "2026-11-19-bond-app-primer-arranque"
description: "Primer arranque digno de bond-app: estado real sin orquestador, barra de título honesta y kanban ocupando todo el workspace."
created_at: "2026-11-19T06:34:54Z"
has_completed_all_phases: true
---

# Primer arranque digno: sin orquestador, estadísticas honestas y kanban completo

## Source and revision

- Plan identifier: `bond-app-primer-arranque`.
- Source: revisión manual de bond-app por el usuario (captura de 2026-11-19 con el orquestador sin arrancar), prueba manual pendiente de P4 en `docs/plans/2026-11-17-bond-app-deuda.md`.
- Reviewed revision: bond-app `main` en `294aba4` (v0.1.4).
- Reference repository and branch: `repos/bond-app`, rama `main`.
- Design baseline: tema `app/themes/bond-dark.json` y los placeholders de columna ya en el diseño (P4 de deuda: borde discontinuo).
- Approval: aprobado por el usuario el 2026-11-19: «vamos con la propuesta de trabajo. Ademas quiero que el panel de kanban este ocupando todo el workspace y no cortado como sale ahora (no tenemos terminales por defecto)».

## Goal

Con el orquestador sin arrancar, el tablero muestra un estado real y orientativo (sin texto de error crudo ni kanban de ceros), la barra de título no miente con ceros, y el kanban ocupa todo el alto del workspace por defecto (sin terminales no hay recorte).

## Scope and exclusions

Cambia: `app/mods/bond-board/main.js` (estados de arranque), `app/mods/bond-titlebar/main.js` (estadísticas ausentes), `app/layouts/bond.json` (mínimo del bloque `board`), tests de `tests/ui/`.

No cambia: la API del orquestador, la consola de terminales del layout (sigue oculta por defecto), el estado de clicks personal del usuario (`layouts/.state/`, propiedad de herdr-app: se restaura a mano con `layout.reset` o arrastrando), versioneo ni publicación.

## Verified context

- Observado: el banner crudo está en `app/mods/bond-board/main.js:1030` (`No hay respuesta de ${apiUrl()}: ${this.apiError}` con el mensaje completo de reqwest).
- Observado: `renderBoard` publica `bond.board_stats` con ceros aunque el refresco haya fallado (`bond-board/main.js:1003`), y `bond-titlebar/main.js:100-103` defaultea a 0 → «Tablero: 0 tickets · Gasto $0.00» con la API caída.
- Observado: el recorte del kanban NO es del mod. El estado de clicks del usuario (`~/.config/herdr-app/layouts/.state/bond.json`) fija `board` a `px: 38` —el `min` del layout—; las columnas quedan a alto 0. Muestreo de píxeles de la captura: bajo el banner solo canvas `#07090e`.
- Observado: forzando `apiError` en una copia del mod, `herdr-app check --print-spec` muestra las 5 columnas con sus placeholders en el árbol → el árbol está bien; el problema es de alto del bloque.
- Hipótesis (no confirmada): el `px: 38` viene de un arrastre o resize histórico del divisor; los clicks sobreviven a reinicios según la doc de herdr-app.

## Decisions, dependencies, and risks

- D1 — Estado dedicado «Sin conexión con el orquestador» (tarjeta centrada con explicación, botón Reintentar y el error crudo tenue y pequeño) en lugar del banner crudo + kanban de ceros; si la API cae tras cargar, se mantiene el último kanban con un banner compacto sin crudo. (usuario, 2026-11-19) — registro: `docs/decisions/2026-11-19-estado-dedicado-sin-conexion-con-el-orquestador-en-bond-board.md`.
- D2 — `bond.board_stats` solo se publica con carga exitosa; la barra de título muestra `—` cuando no hay estadísticas. (usuario, 2026-11-19) — registro: `docs/decisions/2026-11-19-bond-board-stats-solo-con-carga-exitosa-barra-de-titulo-con.md`.
- D3 — El kanban ocupa todo el workspace por defecto: se sube el `min` del bloque `board` de 38 a 240 px en `app/layouts/bond.json` para que ningún click pueda aplastarlo hasta invisibilizarlo; el `weight` (consola oculta) ya le da el alto completo. (usuario, 2026-11-19, en su mensaje de aprobación) — registro: `docs/decisions/2026-11-19-kanban-a-todo-el-workspace-min-del-bloque-board-a-240-px.md`.
- Dependencias: ninguna (P1–P4 del plan de deuda integradas y publicadas en 0.1.4).
- Riesgos: no tocar la ventana ni los ficheros de clicks del usuario al probar; `min: 240` debe convivir con la consola (240 + 120 de mínimo de la consola ≤ alto típico). Recuperación: bajar el `min` o `layout.reset bond`.

## Phases

### P1: primer arranque honesto y kanban completo

- Outcome: al abrir herdr-app sin `bond-app start`, el tablero muestra la tarjeta «Sin conexión con el orquestador» con el cómo arreglarlo y un botón Reintentar; la barra de título muestra `—`; con la API arriba, el kanban llena el workspace.
- Owning repository: `repos/bond-app`.
- Dependencies: ninguna.
- Affected contracts: clave compartida `bond.board_stats` (solo publicada tras carga exitosa; la barra de título trata la ausencia como `—`); estados visibles nuevos `bond-loading` y `bond-api-down` en `bond-board`; `min` del bloque `board` del layout `bond`.
- Repos: bond-app
- Acceptance criteria:
  1. Sin API desde el arranque: sin kanban ni crudo rojo; tarjeta centrada `bond-api-down` con título, indicación de arrancar `bond-app start`, aviso de reintento cada 3 s y botón Reintentar que fuerza un refresco; el error crudo queda en texto pequeño tenue.
  2. API caída tras una carga exitosa: se conserva el último kanban con banner compacto «Sin respuesta del orquestador; reintentando…» sin el mensaje crudo.
  3. Primer refresco en vuelo: «Cargando el tablero…» tenue (`bond-loading`); nunca kanban de ceros falsos.
  4. `bond.board_stats` solo se publica con carga exitosa; sin ella la barra muestra «Tablero: —» y «Gasto: —».
  5. `app/layouts/bond.json`: `min` de `board` = 240; con la consola oculta el kanban ocupa todo el alto del workspace; con API OK y 0 tickets se ven las 5 columnas con sus placeholders.
  6. `tests/ui` cubre los tres estados del tablero y la barra sin estadísticas; `npm run typecheck`, `npm test`, `npm run test:ui` y `herdr-app check` de los mods tocados, en verde.
- Actions:
  - [x] Añadir `renderApiDown()` y `renderLoading()` a `bond-board` y condicionarlos en `renderBoard`; banner compacto sin crudo cuando hay datos previos; gate de `bond.board_stats` por `loaded`.
  - [x] `bond-titlebar`: distinguir estadísticas ausentes de ceros y pintar `—`.
  - [x] `app/layouts/bond.json`: `min` de `board` a 240.
  - [x] Tests de spec en `tests/ui/mods.test.ts` (copia scratch con estado forzado, como los diálogos existentes) y ajustar lo que asuma los ceros.
  - [x] Ejecutar verificaciones y registrar resultados.
  - [ ] Indicar al usuario cómo limpiar su click (`layout.reset bond` o arrastrar el divisor) y parar para revisión en su ventana.
- Verification: en el worktree de bond-app: `npm ci --ignore-scripts`, `npm run typecheck`, `npm test`, `npm run test:ui`, `herdr-app check` de `bond-board` y `bond-titlebar`. Prueba manual del usuario en su ventana con la API caída y en marcha, claro y oscuro.
- Risks and recovery: ver arriba; no se toca la ventana del usuario sin su permiso explícito.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented (commit `409f46d` en `plan/bond-app-primer-arranque`) | passed | accepted (usuario en su ventana, 2026-11-19) | typecheck OK; `npm test` 199/199; `npm run test:ui` 50/50 (test «primer arranque…» en verde); `herdr-app check` OK en ambos mods; instalado con `npm run app:install` y click de 38 px limpiado con `layout.resize` |

last_implementation_at: 2026-11-19T06:50:00Z

## Next step

P1 aceptada y comiteada (`409f46d`). Falta integrar la rama `plan/bond-app-primer-arranque` en `main` del worktree de bond-app (fast-forward) y, si procede, cortar release; el plan de deuda `2026-11-17-bond-app-deuda.md` sigue con su P5 pendiente. Alternativa: parar aquí.

## Evidence and tracking

Sin issues en GitHub. Este plan es la fuente de verdad local; el progreso vive en la tabla de arriba. Decisiones D1–D3 registradas en la memoria de decisiones del hub.

## Optional handoff to another skill

El plan no se autoriza a sí mismo. Para pasar a `plan-execute`: objetivo, fase P1, contratos, criterios, comprobaciones y la aprobación del usuario citada arriba.
