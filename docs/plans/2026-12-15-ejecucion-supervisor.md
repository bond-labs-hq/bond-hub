---
name: "2026-12-15-ejecucion-supervisor"
description: "Supervisor: agente persistente con control de la factoría Bond — supervisa tickets, ayuda si se cuelgan, informes de status; ambición: hacer todo lo que se hace desde la UI. Borrador para refinar."
created_at: "2026-12-15T00:00:00Z"
last_implementation_at: "2026-12-18T13:39:28Z"
has_completed_all_phases: true
---

# Supervisor: agente de control de la factoría

## Source and revision

- Plan identifier: `2026-12-15-ejecucion-supervisor`
- Source: petición del usuario (2026-12-15), refinada en conversación: el supervisor es un **agente** (siempre el mismo; tipo configurable desde Ajustes: claude, pi, codex, agy o copilot) con **control de toda la factoría**; **no se crea un ticket para él**; un **botón nuevo junto a «Agentes»** da acceso al supervisor. Funcionalidades del primer acercamiento: supervisar los tickets, ayudar si alguno se cuelga, y entregar un informe-resumen del status de todo lo que se está trabajando (posible resumen por proyecto). Ambición: **hacer cualquier cosa que se hace desde la interfaz de Bond** (crear un ticket, etc.). Caso de uso original: dejar Bond desatendido unas horas (dormir) y que los tickets en marcha sigan orquestándose. Solo tickets «supervisables», activables al darlos de alta con **check marcado por defecto**.
- Reviewed revision: `6602a6c` (`main`, v0.7.4 publicado)
- Design baseline: [AGENTS.md](../../AGENTS.md), [orchestrator.ts](../../src/core/orchestrator.ts) (`reconcile`, `checkAgentWaiting`, `checkStuckAgents`, `nudgeRun`, `relaunchTarget`), [watchdog.ts](../../src/core/watchdog.ts), [loop.ts](../../src/core/loop.ts), [stuck.ts](../../src/core/stuck.ts), [hc-client.ts](../../src/runner/hc-client.ts); mods de bond-app (`bond-agents`, `bond-board`)
- Approval: **accepted** — aceptación humana 2026-12-21 («todo, la 1, la 2, la 3»): fases P0-P3 y decisiones de los repos aceptadas.
- Refinamientos (conversación 2026-12-15): autonomía **configurable**; en interactivo, modo **YOLO** (autorizado explícitamente) ve y actúa sobre todo, sin YOLO solo informa y la persona autoriza cada acción; las operaciones **destructivas siempre se confirman**; la superficie de control empieza con **skill+API (curl)**.

## Goal

Un **agente supervisor** persistente en Bond: entidad propia (no un ticket/run), con botón en la UI junto a «Agentes», que supervisa la factoría, ayuda cuando un ticket se cuelga, entrega informes-resumen del status del trabajo y —ambición— capaz de hacer cualquier cosa que se hace desde la interfaz de Bond.

## Caso de uso (propuesta, a refinar)

1. José elige en Ajustes el agente del supervisor (p. ej. pi).
2. El botón nuevo de Bond junto a «Agentes» abre la sesión del supervisor (su espacio/terminal propio, como un agente, pero sin ticket).
3. «¿Cómo vamos?» → el supervisor lee el estado de la factoría (runs, tickets, equipos) y entrega un informe-resumen, posiblemente por proyecto (repo/hub).
4. Un ticket se cuelga (agente parado, terminal cerrado) → José se lo pide al supervisor → este nutre/relanza con handoff y explica qué hizo.
5. De noche (desatendido): si el modo vigilia está activado, el supervisor revisa periódicamente los runs **supervisables**, ayuda mecánicamente (relanzar terminales cerrados, reanudar tras reinicio) y deja un digest para la mañana.
6. Ambición: «crea un ticket para X» → el supervisor lo hace por API, igual que la UI.

## Qué es y qué no es

- **Es**: una sesión de agente persistente gestionada por Bond (identidad reanudable, «siempre el mismo»), con acceso a la API del orquestador (token) y a hc = superficie de control de la factoría; entrada propia en la UI; tipo de agente desde Ajustes.
- **No es**: un ticket/run (no sale en la lista de runs, no consume su presupuesto); no sustituye a los mecanismos deterministas (watchdog/reconcile/stuck/loop siguen como red de seguridad — el supervisor consume sus hallazgos); en v1 no tiene autonomía destructiva irrestricta de noche (guardas, abajo).

## Arquitectura

### Entidad supervisor
- Sesión de agente persistente en el host (máquina del orquestador), del tipo configurado en Ajustes (pi/claude/codex/agy/copilot) + modelo.
- Sesión propia e identidad persistente: las sesiones de los agentes viven en disco y se reanudan al reiniciar («siempre el mismo»).
- Un skill/AGENTS.md de supervisor que define su rol y las operaciones disponibles.
- Token del orquestador (`~/.bond-app/token`) + hc: superficie de control completa.

### UI (bond-app)
- Botón nuevo junto a «Agentes» → abre/ancla la sesión del supervisor (su espacio/terminal, reutilizando la infraestructura de hc, como los terminales de agente).
- Vista del supervisor: su sesión (chat/terminal) y, si procede, panel de status de la factoría y digest.
- Como mod (siguiendo «el core de la app es pequeño; el resto son mods»).

### Superficie de control («cualquier cosa que hace la UI»)
- La UI actúa vía la **API REST del orquestador** (+ hc para terminales). El supervisor, con token + hc, alcanza la misma superficie: crear/editar tickets, listar runs y su status, team-status, terminals, closed-agents, nudge, relaunch, cancel, pr/deliver, ajustes…
- Ergonomía (abierta): (a) un skill que documenta la API para el agente (curl), (b) un CLI pequeño (`bond supervisor …`), o (c) un **servidor MCP** que expone las operaciones como herramientas (los 5 agentes hablan herramientas de forma nativa). Propuesta: empezar por (a) y evolucionar a (c) si la ergonomía lo pide.
- Auditoría: registro de las acciones del supervisor (eventos `supervisor.*` + log de API).

### Ajustes
- Agente del supervisor (pi/claude/codex/agy/copilot) + modelo; el por defecto se configura al arranque de bond y se cambia en Ajustes.
- **Modo YOLO** (on/off, activación explícita): con él, en interactivo el supervisor ve y actúa sobre todo sin pedir aprobación por acción (todo auditado). Sin él, modo estándar: solo informa y cada acción requiere tu autorización.
- **Autonomía** (configurable): vigilia nocturna on/off + intervalo + topes. La acción autónoma se acota a los tickets **supervisables**.
- On/off global del supervisor.

### Flag `supervisable` (reposicionado)
- `Ticket.supervisable?: boolean`, default **true**; check en el form de alta (bond-board), marcado por defecto.
- Rol: acota la **acción autónoma** (la vigilia nocturna solo toca mecánicamente los tickets supervisables; el resto, informar/señalar). En **interactivo** manda el permiso: con YOLO actúa sobre todo; sin YOLO, informa y autorizas cada acción.

### Funcionalidades del primer acercamiento
1. **Supervisión**: lee el estado de la factoría (runs, tickets, equipos, hallazgos de stuck) e informa/señala.
2. **Ayuda cuando algo se cuelga**: nudge acotado, relanzar terminal cerrado con handoff, reanudar tras reinicio — reutiliza primitivas existentes (`relaunchTarget`, `nudgeRun`, `getClosedAgents`, `stuck.ts`).
3. **Informe-resumen**: status de todo lo que se está trabajando, agrupado por proyecto (repo/hub); en el chat del supervisor.

## Autorización (modo interactivo)

- **Modo estándar (por defecto)**: el supervisor **informa**; cada acción que quiere hacer queda como **propuesta pendiente** que apruebas o rechizas en la UI (cola de autorizaciones). Nada se ejecuta sin tu visto bueno.
- **Modo YOLO** (lo autorizas explícitamente en Ajustes): ve y **actúa sobre todo** sin pedir aprobación por acción; todo queda auditado (eventos `supervisor.*`).
- **Destructivas — siempre confirmar**: cancelar/terminar runs, borrar (ticket/run/rama), mergear/entregar PRs, cambiar presupuesto/timeout, parar un loop… **siempre** piden confirmación explícita, **aunque YOLO esté activo**. En modo autónomo (no hay nadie que confirme) **no se hacen**: se señalan para la mañana.

## Guardas (modo autónomo)

- Topes por run y por noche (relanzamientos, nudges) + backoff si una acción falla repetido.
- Nunca: cancelar/terminar (salvo aprobación explícita), mergear/entregar PRs, cambiar scope, gastar más del presupuesto, reiniciar timeouts/budgets.
- Operaciones destructivas: **siempre confirmar** (decidido); en modo autónomo no se ejecutan, se señalan para la mañana.
- Auditoría de toda acción; kill switch global (Ajustes).

## Fases

- **P0 — entidad + botón + superficie de control (supervisión de solo lectura)**: Ajustes (agente), sesión persistente (terminal/espacio hc), botón junto a Agentes en la UI, skill con la documentación de la API, informe de status interactivo. Aún no actúa.
- **P1 — ayuda interactiva + autorizaciones**: nudge/relanzar/reanudar a petición; cola de propuestas/autorizaciones (modo estándar) y modo YOLO; destructivas siempre con confirmación; auditoría y topes. Flag `supervisable` end-to-end (form de alta).
- **P2 — vigilia nocturna (autónoma)**: despertares periódicos con brief acotado sobre runs supervisables, acciones mecánicas con topes/backoff, digest de la mañana.
- **P3 — paridad total con la UI + pulido**: MCP/CLI si la ergonomía lo pide, informes como artefacto, modo de confirmación para destructivas, panel del supervisor.

## Preguntas abiertas (para refinar)

Resueltas en la conversación del 2026-12-15:
- ~~Autonomía~~ → **configurable** (Ajustes): interactivo siempre disponible; vigilia nocturna on/off + intervalo + topes.
- ~~Acceso interactivo~~ → **YOLO** (autorizado explícitamente): ve y actúa sobre todo; sin YOLO: informa y autorizas cada acción.
- ~~Superficie de control~~ → **skill + API (curl)** para empezar; MCP/CLI después si la ergonomía lo pide.
- ~~Destructivas~~ → **siempre confirmar** (aunque YOLO); en autónomo no se ejecutan, se señalan.

Resueltas también en la conversación del 2026-12-15:
- ~~Informes~~ → **en el chat del supervisor** (sin fichero aparte); «por proyecto» = agrupado por repo/hub.
- ~~Persistencia~~ → **identidad persistente** (el skill/AGENTS.md define el rol); sesión reanudada entre arranques.
- ~~Relación con el loop~~ → **complementario**: el loop orquesta dentro de un run (gru); el supervisor vela por todos desde fuera.
- ~~Agente por defecto~~ → **configurable al arranque de bond y en Ajustes**.
- ~~Lista de «destructivo»~~ → cancelar/terminar run, borrar (ticket/run/rama), merge/entregar PR, cambiar presupuesto/timeout, parar un loop.
- ~~UX de autorizaciones~~ → cola de propuestas en el panel del supervisor + aviso cuando haya alguna pendiente.

## Progress

| Fase | Implementación | Verificación | Integración | Aceptación humana |
| --- | --- | --- | --- | --- |
| P0 | implemented (2026-12-18, loop `plan-loop`) | passed — verificado en main por el orquestador | bond-orchestrator `a1284d5` (merge de `plan/ejecucion-supervisor-p0`, commits 3541199 + 04f8bd5); bond-app `25de19b` (merge, commits 87fb547 + 2c0a5b6) | accepted (2026-12-21, user) |
| P1 | implemented (2026-12-18, loop `plan-loop`) | passed — verificado en main por el orquestador | bond-orchestrator `fbe630f` (merge de `plan/ejecucion-supervisor-p1`, commit ebbb967); bond-app `8002f4d` (merge, commit 45dacaf) | accepted (2026-12-21, user) |
| P2 | implemented (2026-12-18, loop `plan-loop`) | passed — verificado en main por el orquestador | bond-orchestrator `6fd7a3a` (merge de `plan/ejecucion-supervisor-p2`, commits b0dfdee + e564d77); bond-app `aeb9196` (merge, commits 8656254 + 9145693 + 45a3512) | accepted (2026-12-21, user) |
| P3 | implemented (2026-12-18, loop `plan-loop`) | passed — verificado en main por el orquestador | bond-orchestrator `f45da70` (merge de `plan/ejecucion-supervisor-p3`, commits 02a1932 + f1e2039); bond-app `d9c7205` (merge, commits 2e8ec86 + 9fcfdaf) | accepted (2026-12-21, user) |

### Evidence P3

- Verificación ejecutada en main: bond-orchestrator typecheck limpio y `npm test` 783/785 (2 preexistentes p3-debt); bond-app typecheck limpio, `npm run test:ui` 177/177 y `npm test` 661/663 (mismos 2).
- Dos rondas de revisión: r1 CAMBIOS_REQUERIDOS — la UI no consumía el flag `destructive:boolean` del orquestador y duplicaba la lista de kinds (corregido en 9fcfdaf); falta de test del límite de scope y documentación de eventos sin run_id (corregidos en f1e2039); r2 APROBADA en ambos repos. Path traversal en informes verificado seguro por el revisor.
- Alcance cerrado por decisiones del orquestador: MCP/CLI fuera (el plan lo condiciona a ergonomía; sin datos de uso); destructivas ejecutables al aprobar solo con primitiva existente (`cancel`, `deliver`, `stop-loop`); `delete`/`merge`/`budget` → 400 al proponer (se hacen desde la UI).
- Runs: `docs/decisions/runs/2026-12-18-*-p3*.md`.
- Revisión humana hecha (2026-12-21): fases y decisiones `proposed` de los agentes aceptadas por el usuario («todo, la 1, la 2, la 3»); prueba real con hc hecha (ver Evidence).

### Evidence P2

- Verificación ejecutada en main: bond-orchestrator typecheck limpio y `npm test` 766/768 (2 preexistentes p3-debt); bond-app typecheck limpio, `npm run test:ui` 172/172 y `npm test` 661/663 (mismos 2).
- Dos rondas de revisión: r1 CAMBIOS_REQUERIDOS — [ALTO] `vigilAct` descartaba `params` y relaunch/resume fallaban siempre en vigilia disparando backoff falso (corregido en e564d77 con tests de éxito y documentación en el skill); r2 — orchestrator limpio, [MEDIO] la nota corregida sobre YOLO seguía gateada `.when(yolo)` en bond-app (corregida en 45a3512, verificada por el orquestador en el diff: ungating exacto de 3 líneas). Runs: `docs/decisions/runs/2026-12-18-*-p2*.md`.
- Guardas server-side verificadas por el revisor: supervisable obligatorio, destructivas 400, topes 5/24h + noche (12h) → 429, backoff 3 fallos, actor `vigilia` en auditoría; destructivas señalizadas en el digest, nunca ejecutadas (aunque YOLO).
- Anotado por el revisor (no bloqueante): relaunch sin `name` válido crea acción failed y consume hueco del tope 5/24h; `/vigilia/actions` no exige despertar en curso (decisión registrada en el repo).
- Pendiente de revisión humana (no bloquea): una noche real de vigilia con hc y runs reales (temporizadores, digest al chat).

### Evidence P1

- Verificación ejecutada en main: bond-orchestrator `npm run typecheck` limpio y `npm test` 740/742 (2 preexistentes p3-debt); bond-app typecheck limpio, `npm run test:ui` 165/165 y `npm test` 661/663 (mismos 2 preexistentes).
- Una ronda de revisión, veredicto APROBADA en ambos repos (runs `docs/decisions/runs/2026-12-18-{kevin,stuart}-revisa-la-fase-p1-*.md`). Hallazgos no bloqueantes anotados para pulido (P3): badge de pendientes puede quedar rancio con el orquestador caído (bond-supervisor/main.js ~124-133; en fallo, ocultar badge o marcarlo «desconocido»); typo ES/EN en el skill empaquetado (supervisor-skill.ts ~104); falta test de persistencia del tope tras reinicio; con YOLO una propuesta emite dos eventos supervisor.action (pending→executed), documentar o deduplicar.
- Hueco conocido asumido por diseño (anotado por el revisor): las guardas de destructivas en P1 son convención del skill + 400 en /actions; el supervisor tiene token completo y podría llamar otros endpoints vía shell. Endurecimiento (allowlist de endpoints para el token del supervisor) candidato a P2/P3.
- Pendiente de revisión humana (no bloquea): verificación visual de la cola de propuestas, badge y toggle YOLO con hc real.

### Evidence P0

- Verificación ejecutada en main (no en worktree): bond-orchestrator `npm run typecheck` limpio y `npm test` 726/728 (los 2 fallos son preexistentes de entorno en `tests/unit/p3-debt.test.ts`, confirmados también en main); bond-app `npm run typecheck` limpio, `npm run test:ui` 158/158 y `npm test` 661/663 (mismos 2 preexistentes).
- Dos rondas de revisión (rev1: CAMBIOS_REQUERIDOS en orchestrator — carrera de `session/start` [ALTO], runs finished en el status, falta test post-reinicio; rev2: APROBADA en ambos repos). Correcciones: `04f8bd5` (orchestrator) y `2c0a5b6` (app).
- Runs del loop en la memoria de decisiones del hub: `docs/decisions/runs/2026-12-18-{kevin,stuart,bob,dave}-*.md` (8 runs: implementación, revisión r1, corrección, revisión r2 por repo).
- Previo al loop: integrado en main del orquestador el incremento pre-existente del flag `supervisable` (merge `5c8f425`, rama `team/supervisor-p0`, commit `dc93dd9`), verificado por el orquestador (typecheck verde; tests sin regresión).
- Pendiente de revisión humana (no bloquea): verificación visual de la UI (botón «Supervisor» junto a «Agentes», panel, ajustes, check «Supervisable» en el alta) con un orquestador y hc reales — los agentes la probaron estáticamente (mods.test/herdr-app check) sin hc real.
- Limitación conocida de P0 (anotada por los devs): si el terminal hc del supervisor muere, la sesión se reinventa sin reanudar la sesión anterior del agente; el «siempre el mismo» pleno (--resume) queda para P1.

### Prueba real (2026-12-18, post-integración)

Recorrido con el orquestador del repo (puerto 6969, data-dir `~/.bond-app`) y la sesión del supervisor viva (hc `t55`):

- Ajustes P0-P3 vía API; sesión persistente arrancada; skill `AGENTS.md` generado (0600).
- «¿Cómo vamos?» → informe-resumen por proyecto en el chat **y guardado como artefacto** (`POST /reports`, id `7c60fd6f…`).
- Cola de propuestas: nudge propuesto por el supervisor → `pending` (`destructive:false`) → aprobado por API → `executed` (el nudge llegó al terminal `t44`); auditoría `supervisor.action` ×2 y `supervisor.report` ×1.
- Vigilia: despertar manual OK (digest «sin problemas»); **despertar automático real a las 14:02 UTC**: detectó el run del ticket «Feature Modo Supervisor» en espera, ejecutó un nudge con actor `vigilia` y lo contó en `actions_in_night` — el caso de uso original (Bond desatendido) verificado en vivo.
- UI: mods del repo sincronizados a `~/.config/bond-app/mods` (home real de la app de escritorio; `app:install` por defecto apunta a `~/.config/herdr-app`); backup en `/tmp/bond-app-mods-backup-20261218`. Pendiente de confirmación visual: botón «Supervisor», panel Factoría, cola y ajustes.
- Anotación del propio recorrido: quedaba pte. confirmación del usuario del botón Supervisor en la UI al momento del despertar automático de la vigilia.

## Scope and exclusions

- **Incluye**: agente supervisor persistente (configurable en Ajustes), botón de UI junto a Agentes, superficie de control (API+hc+skill), supervisión/ayuda/informes interactivos, vigilia nocturna (P2, con guardas), flag `supervisable`, auditoría.
- **Excluye (v1)**: supervisor como ticket/run; sustituir los mecanismos deterministas; supervisar runs en otras máquinas; cambios en el loop; autonomía destructiva irrestricta sin auditoría/confirmación.
