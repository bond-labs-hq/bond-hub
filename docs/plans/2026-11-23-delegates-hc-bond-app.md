---
name: "delegates-hc-bond-app"
description: "Delegates de bond por hc dentro de bond-app mediante el flag BOND_APP, con skills por variante y el panel Agentes mostrando todos los terminales del run"
created_at: "2026-11-23T08:30:52Z"
has_completed_all_phases: true
---

# Delegates por hc dentro de bond-app (flag `BOND_APP`) y panel Agentes completo

## Fuente y revisión

- Identificador del plan: `delegates-hc-bond-app`.
- Fuente: conversación del 2026-11-23 (prueba pi→agy con delegate: el delegado quedó sin sesión y fuera del panel Agentes).
- Revisión revisada: bond `main` (56a9b4a), bond-app `main` (825c068).
- Repositorio y rama de referencia: hub `bond-hub`, rama `main`.
- Base del diseño: decisiones D7 (credenciales por stdin, nunca env), D-Z (agy `-i`, horneado en imagen), D-AA (todas las credenciales por run), conversación de diseño del flag `BOND_APP` (aprobada por el usuario el 2026-11-23).
- Aprobación: contenido y destino aprobados explícitamente por el usuario el 2026-11-23 («si, dale caña»).

## Objetivo

Dentro del contenedor de bond-app (imagen con `ENV BOND_APP=1`), los delegates de bond (lanzar, leer y hablar con un agente delegado) funcionan íntegramente por hc contra el hc del contenedor, y el panel Agentes del tablero muestra todos los terminales vivos del run (orquestador y delegados), espejables como paneles nativos de herdr-app. Fuera del contenedor, bond se comporta exactamente como hasta hoy.

## Alcance y exclusiones

Cambia: selección de transporte en bond (`herdr` por defecto, `hc` con `BOND_APP=1`), variantes hc de las skills de delegación instaladas en build, flag `BOND_APP=1` en la imagen del runner y en el launch de bond-app, endpoint de terminales por run y panel Agentes enriquecido.

Se conserva: todo el flujo herdr clásico fuera del contenedor (byte a byte), el régimen D7 de credenciales, la topología actual de paneles del tablero.

Excluido: unificar herdr clásico y hc en un solo producto; paneles hermanos del clásico sobre hc (no existen: en hc cada agente es una terminal de la máquina); espejado automático en herdr-app (lo hace «Sincronizar Terminal» del usuario); nada de credenciales por variable de entorno (D7 sigue mandando).

## Contexto verificado

- bond (`repos/bond`): `cli/herdr.mts` concentra el transporte actual (`herdr agent start/read/prompt`, socket `HERDR_SOCKET_PATH`); existe `cli/hc.mts` (cliente hc que ya usa bond dentro del contenedor). Comandos: `npm run typecheck` (tsc), `npm test` (bun test).
- bond-app (`repos/bond-app`): `src/runner/hc-client.ts` ya lista terminales de una máquina con agente/estado/turno (`listTerminals`, P9); el panel `app/mods/bond-agents/main.js` se construye solo con `/runs`, `/tickets` y `/runs/:id/team-status`, por lo que un delegado abierto dentro del contenedor no le existe; `runner/Dockerfile` y `runner/setup.sh` viven en este repo; el launcher arma `bond tui --agent <x> -- …` en `src/core/orchestrator.ts`. Comandos: `npm run typecheck`, `npm test`, `npm run test:ui`.
- Herdr en el host: dos sistemas separados — herdr clásico (socket `~/.config/herdr/herdr.sock`) y herdr-app (GUI cuya core es hc: `/run/user/1000/herdr-core/default.sock`). `hc` del host (0.1.21) verificado: `hc ls` lista máquinas de runs y `hc run --bg` crea terminales visibles de forma nativa en herdr-app.
- Dentro de un contenedor de run, el hc del contenedor ya expone el terminal del agente (`hc ls` observado en runs reales: máquina `bond-run-…` con `t1`).
- Hecho observado en la prueba del usuario: pi delegó en agy dentro del run; agy quedó como `w1:p2` del herdr del contenedor y no apareció en el panel Agentes.

## Decisiones, dependencias y riesgos

- D-BB — `BOND_APP=1` selecciona el transporte hc en bond; ausente o falsa, el comportamiento herdr clásico queda intacto como contrato de compatibilidad (usuario, 2026-11-23; registrada como aceptada).
- D-CC — Las skills de delegación se instalan por variante según la variable presente en build (`bond setup` dentro de la imagen instala la variante hc); el host conserva la variante clásica; sin condicionales en uso (usuario, 2026-11-23; registrada como aceptada).
- Depende de comportamiento ya aceptado: D-Z (agy `-i` y horneado onboarding/trust) y D-AA (todas las credenciales del usuario en cada run) — sin ellas el delegado agy no funcionaría ni por hc.
- Riesgo: regresión en el camino clásico → mitigado por C1 con test dedicado que sin variable no cambia ninguna ruta de código.
- Riesgo: hc no tiene conceptos del clásico (paneles hermanos) → la variante hc no los simula; se documenta la topología terminal-de-máquina.
- Riesgo: imágenes de runner viejas sin `ENV` → el launcher de bond-app pasa `-e BOND_APP=1` explícitamente (defensivo).
- Seguridad: la variable es un flag sin secreto; credenciales siguen vía stdin a 0600 (D7).

## Fases

### P1: Transporte hc en bond tras `BOND_APP`

- Resultado: con `BOND_APP=1`, `bond team`/delegate lanzan, leen y hablan con agentes vía hc (`hc run --bg`, `hc read`, `hc prompt`, `hc kill`); sin variable, herdr clásico idéntico a hoy.
- Repositorio: bond.
- Dependencias: ninguna.
- Contratos afectados: selección de transporte en `cli/herdr.mts`/`cli/hc.mts`; funciones `defaultAgentArgs`, `preparePane`, `visibleScreen`, `pendingQuestion` con implementación hc cuando aplica (C2); C1 sin cambios en la ruta herdr.
- Repos: bond.
- Criterios de aceptación:
  - Con `BOND_APP=1` en el entorno, las llamadas de delegación producen invocaciones hc (`run --bg`, `read`, `prompt`) contra el socket por defecto del contenedor (verificable con doble falso en tests).
  - Sin `BOND_APP`, las mismas llamadas producen exactamente las invocaciones herdr actuales (test de oro C1).
  - `agentPath`/PATH de agy (`~/.local/bin`) sigue resuelto en hc.
- Acciones:
  - [ ] Añadir selección de transporte y capa hc para delegación (start/read/prompt/wait/kill).
  - [ ] Tests con falso de hc y falso de herdr (bun test).
  - [ ] Ejecutar `npm run typecheck` y `npm test` y registrar salidas.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: en `repos/bond`, `npm run typecheck && npm test`; evidencia: salidas reales y nombres de tests nuevos.
- Riesgos y recuperación: si una primitiva hc no cubre algo del flujo (p. ej. espera de pregunta), se queda en herdr y se documenta; no se fuerza.

### P2: Variantes hc de las skills de delegación

- Resultado: `bond setup` ejecutado con `BOND_APP` presente instala las skills bond-delegate/bond-team en su variante hc (comandos `hc run/read/prompt`); sin la variable, las variantes clásicas tal cual.
- Repositorio: bond.
- Dependencias: P1 (los comandos hc documentados deben ser los reales).
- Contratos afectados: contenido de skills del catálogo instaladas por setup (C3); ninguna en el host.
- Repos: bond.
- Criterios de aceptación: con la variable, la skill instalada menciona hc y no herdr; sin ella, la instalada es idéntica a la actual (test comparando contenido instalado en ambos modos).
- Acciones:
  - [ ] Variantes de texto de las skills y selección por variable en el instalador.
  - [ ] Tests de instalación en ambos modos.
  - [ ] `npm run typecheck && npm test` con salidas.
  - [ ] Evidencia y parada para revisión.
- Verificación: `npm run typecheck && npm test` en `repos/bond`.
- Riesgos y recuperación: duplicar texto de skills puede divergir → mantener diferencias mínimas (solo la sección de transporte) y test que lo vigile.

### P3: Flag `BOND_APP=1` en la imagen y en el launch del contenedor

- Resultado: la imagen del runner declara `ENV BOND_APP=1` y el launcher de bond-app pasa `-e BOND_APP=1` al crear el contenedor del run (defensivo con imágenes viejas).
- Repositorio: bond-app.
- Dependencias: ninguna (complementa P1 cuando coinciden).
- Contratos afectados: `runner/Dockerfile`, creación de contenedor en `src/core/orchestrator.ts`/runner client; sin secretos en el flag.
- Repos: bond-app.
- Criterios de aceptación: contenedor de run vivo tiene `BOND_APP=1` en su entorno (`docker exec … env`); sin reconstruir imagen vieja, el `-e` lo inyecta igualmente; tests unitarios de la creación del contenedor.
- Acciones:
  - [ ] `ENV BOND_APP=1` en `runner/Dockerfile` y `-e` en el launch.
  - [ ] Tests de la lista de env/args del contenedor.
  - [ ] `npm run typecheck && npm test` con salidas.
  - [ ] Evidencia y parada para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:ui` en `repos/bond-app`; `docker exec <run> env | grep BOND_APP` en un run real.
- Riesgos y recuperación: ninguno conocido; flag inocuo para procesos que no lo leen.

### P4: Terminales del run en el panel Agentes

- Resultado: `GET /runs/:id/terminals` devuelve las terminales vivas de la máquina hc del run (agente, estado, turno, `where`), y el panel Agentes lista orquestador y delegados con su «Sincronizar Terminal» ; el refresco periódico hace que un delegado aparezca y desaparezca solo.
- Repositorio: bond-app.
- Dependencias: ninguna (usa `listTerminals` existente).
- Contratos afectados: API pública (añadir endpoint), mod `bond-agents`; ninguno de los existentes cambia.
- Repos: bond-app.
- Criterios de aceptación:
  - Con un run con delegados (varias terminales en su máquina hc), el endpoint lista todas con agente y estado; una terminal inactiva/terminada no aparece como viva.
  - El panel dibuja una fila por terminal y su botón de sincronizar funciona con la dirección real (`<máquina>/<terminal>`).
  - Sin delegados, el panel se ve como hoy.
- Acciones:
  - [ ] Endpoint `GET /runs/:id/terminals` (proxy `hc ls` por run) con manejo de máquina caída.
  - [ ] Panel Agentes: fila por terminal + sincronizar + refresco.
  - [ ] Tests con fake-hc (unit) y del mod (ui).
  - [ ] `npm run typecheck && npm test && npm run test:ui` con salidas.
  - [ ] Evidencia y parada para revisión.
- Verificación: en `repos/bond-app`, los tres comandos; prueba manual en preview con un run con delegado.
- Riesgos y recuperación: hc caído o máquina sin conectar → endpoint devuelve lista vacía con aviso, el panel no rompe.

### P5: e2e imagen + delegación visible y docs

- Resultado: con la imagen reconstruida, un ticket de pi que delega en agy muestra el delegado en el panel Agentes y se puede espejar en herdr-app; README y CHANGELOG de ambos repos documentan `BOND_APP`, la topología hc y el panel.
- Repositorio: bond y bond-app.
- Dependencias: P1, P2, P3, P4.
- Contratos afectados: ninguno nuevo; verificación de C1–C4 juntos.
- Repos: bond, bond-app.
- Criterios de aceptación: e2e real grabado en evidencia (run pi → delegate agy por hc → visible en panel → espejo en herdr-app); sin `BOND_APP` en el host, delegación clásica sigue funcionando (prueba rápida smoke); docs actualizados en los dos repos.
- Acciones:
  - [ ] Reconstruir imagen del runner y verificar `env` del contenedor.
  - [ ] e2e completo en el preview con evidencia (salidas hc y captura del panel).
  - [ ] README/CHANGELOG en bond y bond-app.
  - [ ] Evidencia y parada para revisión.
- Verificación: comandos de cada repo + pasos del e2e descritos en la evidencia.
- Riesgos y recuperación: si el e2e revela huecos del P1, vuelven como `changes_requested` a P1/P2.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | bond `9757476`; typecheck ✓, 808 tests ✓ (test C1 dedicado) |
| P2 | implemented | passed | pending | bond `d5f6f66`; 812 tests ✓ |
| P3 | implemented | passed | pending | bond-app `17f6292`; 330 tests ✓ |
| P4 | implemented | passed | pending | bond-app `4f6081c`; 330 unit + 56 ui ✓ |
| P5 | implemented | passed | pending | e2e en vivo con `bond-app-runner:p7` (bond 1.16.5): delegado antigravity aparece en Agentes y espejado (capturas ses. 2026-11-23); docs: bond `260911b`, bond-app `010a7a6` (claude, dev-claude-2) |

## Siguiente paso

P5 completada: e2e de delegación visible ejecutado durante la sesión (run `bond-run-20261123t112051-aed761`) y documentación en README/CHANGELOG de ambos repos. Solo queda la revisión del usuario para cerrar el plan. Plan: `docs/plans/2026-11-23-delegates-hc-bond-app.md`.

## Evidencia y seguimiento

Evidencia: capturas de la sesión 2026-11-23 (panel con tester-1, delegados espejados). Decisiones D-BB y D-CC en `docs/decisions/` del hub.
