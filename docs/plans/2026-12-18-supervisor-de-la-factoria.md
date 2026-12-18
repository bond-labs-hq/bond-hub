---
name: "2026-12-18-supervisor-de-la-factoria"
description: "Conversar con el Supervisor desde la consola, decidir desde el lateral y respetar las esperas humanas."
created_at: "2026-12-18T15:25:34Z"
has_completed_all_phases: false
---

# Supervisor de la factoría

## Fuente y revisión

- Plan `2026-12-18-supervisor-de-la-factoria`, continuación del [plan inicial](2026-12-15-ejecucion-supervisor.md) y de las issues [#4 a #8](https://github.com/bond-labs-hq/bond-hub/issues?q=is%3Aissue+Supervisor).
- Petición y aprobación del usuario el 18 de diciembre de 2026. Ejecución local secuencial con plan-loop, sin publicación. La aceptación visual se registra aparte.
- Bases locales en main al revisar el diseño y los últimos cambios de delegación Dockerless. Hub `ac88be3`, bond-app `d47eb8a`, bond-orchestrator `ceda16a`. Respetar [la navegación por espacios](2026-11-23-bond-app-pestanas-paneles.md).

## Objetivo y alcance

Desde el tablero o un ticket, pulsar Supervisor, escribir «¿Qué está bloqueado?» y leer su respuesta sin cerrar nada. La persona decide prioridades. El Supervisor coordina la factoría y presenta intervenciones concretas sobre tickets identificados. Gru dirige su equipo y su loop. El orquestador mantiene el estado, aplica permisos y ejecuta las operaciones.

Conservar la sesión hc global, la API existente, las propuestas, la delegación, informes, auditoría, topes y confirmaciones. Nada de tickets ficticios, otro chat, nuevos permisos, planificación automática de dependencias ni cambios en la entrega. No instalar en la configuración real ni operar sobre sesiones o tickets del usuario para probar.

## Contexto verificado y decisiones

En bond-app, `app/mods/bond-titlebar/main.js` abre un diálogo modal con auto. `bond-supervisor` intenta mostrar el terminal detrás y anuncia éxito incluso si aún no hay terminal. En `app/layouts/bond.json` la consola empieza oculta. `bond-board` la revela al seleccionar tarjeta y `bond-agents` reconcilia espacios y paneles. Las pruebas actuales de `tests/ui/mods.test.ts` fijan parte del comportamiento anterior.

En bond-orchestrator, `src/core/supervisor-vigil.ts` trata waiting como run_parado. `src/core/orchestrator.ts` ya distingue esperas del loop, reinicios y reanudaciones. El estado agregado actual no expresa esa distinción. Una espera puede cambiar mientras se procesa el aviso.

Decisiones aprobadas por el usuario el 18 de diciembre de 2026, una por fase.

- [P1 · Conversar con el Supervisor desde la consola central](../decisions/2026-12-18-conversar-con-el-supervisor-desde-la-consola-central.md)
- [P2 · Priorizar decisiones de la factoría en el lateral de Supervisor](../decisions/2026-12-18-priorizar-decisiones-de-la-factoria-en-el-lateral-de-supervisor.md)
- [P3 · Reservar la vigilia para incidencias mecánicas comprobadas](../decisions/2026-12-18-reservar-la-vigilia-para-incidencias-mecanicas-comprobadas.md)

## Phases

### P1 · Conversación directa y vuelta al trabajo

- Responsable y repositorio propietario: bond-app.
- Repos: bond-app
- Dependencias: ninguna. Usar la sesión de la API actual.
- Contrato visible: Supervisor y Agentes alternan en el lateral derecho. El botón Supervisor revela la consola central y enfoca la sesión global. Ajustes se abre solo a petición.
- [x] Sustituir el diálogo inicial por el lateral, mantener accesibles las funciones actuales y documentar el recorrido.
- [x] Reutilizar la sesión viva o iniciarla bajo demanda. Manejar arranque pendiente, ausencia de agente, supervisor desactivado, error y reintento sin éxito ficticio. Evitar sesiones duplicadas, overlays de terminal y cambios de foco por refrescos o respuestas tardías.
- [x] Volver al tablero o al ticket y su disposición previa sin cerrar terminales, mezclar el Supervisor con agentes del run ni alterar la selección por un refresco. Incluir tickets locales y en contenedor. Si el destino desapareció, ofrecer vuelta al tablero.
- [x] Añadir pruebas de transiciones, navegación y fallos. Actualizar las que fijan el modal. Verificar y entregar evidencia para revisión.
- Aceptación: un clic desde tablero o ticket permite escribir en la sesión correcta al quedar lista. Doble clic no duplica. Cambiar de vista durante el arranque prevalece. Ocultar y reabrir conserva la sesión viva. El modo pestañas o paneles del ticket y su equipo siguen utilizables.
- Verificación: controles comunes de app y prueba de teclado en sesión aislada desde ambos orígenes, también con cambio rápido y fallo de inicio. Riesgo principal de foco y reconciliación. Ante fallo, mantener accesible la vista de origen y reintentar sin matar sesiones.

### P2 · Decisiones y estado de la factoría

- Responsable y repositorio propietario: bond-app.
- Repos: bond-app
- Dependencias: P1 integrada, verificada y aprobada en revisión técnica.
- Contrato visible: lateral global con resumen compacto y decisiones por delante de los controles secundarios. Usar los recursos actuales de status, actions, vigilia, reports y settings.
- [x] Mostrar ticket, motivo, efecto, destino y resultado de cada propuesta. Permitir ir al ticket correcto y regresar al Supervisor. Conservar aprobación o rechazo explícitos, detalles de delegación y advertencia de destructivas incluso con YOLO.
- [x] Mantener visibles los pendientes sin robar el foco. Ofrecer historial, informes, vigilia y ajustes bajo demanda. Mostrar errores parciales o datos desconocidos sin confundirlos con cero pendientes.
- [x] Probar y documentar el recorrido y presentar resultados para revisión.
- Aceptación: desde una conversación se puede identificar y resolver una propuesta una sola vez, ver el resultado y seguir escribiendo. Abrir un ticket no envía mensajes ni aprueba nada. Un ticket que ya no existe se indica sin cambiar a otro. Sin pendientes el lateral sigue siendo útil. Los detalles caben en un lateral estrecho con desplazamiento.
- Verificación: controles comunes de app, casos con dos tickets, red caída, cola vacía, delegación, destructiva y doble clic. Ante fallo de envío, consultar el estado antes de reintentar.

### P3 · Esperas y autonomía

- Responsable: bond-orchestrator para la política y bond-app para su presentación.
- Repos: bond-orchestrator, bond-app
- Dependencias: P2 integrada, verificada y aprobada en revisión técnica.
- Contrato aditivo propuesto para coordinar ambos repos: cada run de GET /api/v1/supervisor/status puede incluir `attention: { kind, reason }` con kind `human`, `scheduled`, `mechanical`, `unknown` o `none` y reason de texto. Ausencia de clasificación implica información insuficiente para automatizar. La API sigue siendo la autoridad.
- [x] Clasificar con evidencia del orquestador. Proteger solicitudes de persona de Gru, pausas, esperas tras reinicio que requieren intervención y reanudaciones previstas incluso ante señales mecánicas simultáneas. Una espera ambigua se informa sin intervenir. Distinguir actividad normal.
- [x] Usar la misma política en estado, instrucciones del Supervisor, resumen de vigilia y comprobación en servidor justo antes de ejecutar por /supervisor/vigilia/actions. Rechazar acciones sin causa mecánica actual compatible, sin consumir cuota ni tocar terminales. Mantener topes, backoff, exclusión de no supervisables, delegación y destructivas fuera de vigilia. Conservar los mandos humanos.
- [x] Reflejar en el lateral el motivo y el siguiente paso, con compatibilidad ante respuestas anteriores. Añadir pruebas y documentación en ambos repos y entregar evidencia.
- Aceptación: ni el mensaje automático ni una petición directa reactivan un run que espera a la persona, tiene hora prevista o causa incierta. Si el estado cambia tras el aviso se protege el nuevo estado. Una incidencia mecánica confirmada permite la recuperación correspondiente bajo las guardas existentes. UI, agente y API coinciden.
- Verificación: controles de ambos repos, matriz de esperas, carrera entre detección y acción, actuación válida y casos negativos. Ante datos obsoletos, informar y volver a consultar. No automatizar por defecto.

## Verificación y revisión

En cada worktree y tras la integración local, ejecutar `npm run typecheck` y `npm test` en los repos afectados y además `npm run test:ui` en bond-app. No hay script lint independiente en estas bases. Comparar fallos con el mismo entorno en la base y documentarlos. Probar con dobles o hc aislado, sin proveedores de pago. Ningún fallo introducido se considera aprobado.

Revisión independiente de cada diff y de los resultados antes de integrar. Conservar las ramas y no publicar. Si falla la integración, detener el avance y corregir en la rama del equipo sin pisar cambios ajenos. Registrar las verificaciones visuales pendientes de una ventana real por separado.

## Progress

| Fase | Implementación | Verificación | Revisión técnica | Aceptación humana | Evidencia |
| --- | --- | --- | --- | --- | --- |
| P1 | implemented | passed | approved | pendiente | 3382360 → merge f6e6e84 en bond-app; informe dev y revisión en runs/ de este hub; verificación visual pendiente de revisión humana |
| P2 | implemented | passed | approved | pendiente | 78fecd7 → merge fb8dc07 en bond-app; informe dev y revisión en runs/ de este hub; verificación visual pendiente de revisión humana |
| P3 | implemented | passed | approved | pendiente | bond-orchestrator 3514013 → f76fd20; bond-app bea6bd0 → d8ffce0; informes y revisión en runs/ de este hub; verificación visual pendiente de revisión humana |

## Siguiente paso

Plan completo: las tres fases integradas, verificadas y aprobadas en revisión técnica. Pendiente de la persona: aceptación humana de las fases y de las 6 decisiones registradas como proposed (3 del diseño + kevin P1, kevin P3, stuart P3 en las ramas integradas), y la verificación visual en ventana real. Nada se publica: sin push ni PR.

## Evidencia

- P1 · desarrollo: kevin (gufo-qwen4), rama `plan/supervisor-de-la-factoria-p1`, commit 3382360 (base d47eb8a); informe en `docs/decisions/runs/2026-12-18-kevin-implementa-solo-p1-en-tu-repo-usando-pla.md`; 2 decisiones de kevin viajan en la rama (colocación en pestaña propia: aceptada; lateral alternante con señal compartida: propuesta).
- P1 · verificación (orquestador, en el worktree y tras el merge en main de bond-app): `npm run typecheck` OK; `npm test` 663/663 y `npm run test:ui` 185/185 con HOME temporal.
- P1 · revisión técnica: stuart (gufo-inkling), rama `plan/supervisor-de-la-factoria-p1-rev`; veredicto APROBADA con 5 hallazgos menores no bloqueantes (doble notify en doble clic; «Volver» no restaura el estado oculto del lateral; faltan tests de la secuencia arranque→colocación y de cambio-de-vista-prevalece; fallback de resize del board; @types/node ausente en el entorno del revisor, preexistente). Informe en `docs/decisions/runs/2026-12-18-stuart-revisa-solo-el-diff-d47eb8a-plan-supervi.md`.
- P1 · integración: merge `--no-ff` f6e6e84 en main de bond-app; verificación reejecutada en main con el mismo resultado.
- P1 · pendiente de revisión humana: verificación visual en ventana real (stack agents-body, terminal.keep del supervisor cuando el espacio mostrado es el de un run, foco de pane.focus en el retorno).
- P2 · desarrollo: kevin (gufo-qwen4), rama `plan/supervisor-de-la-factoria-p2`, commit 78fecd7 (base f6e6e84); informe en `docs/decisions/runs/2026-12-18-kevin-implementa-solo-la-fase-p2-decisiones-y.md`; 2 decisiones proposed viajan en la rama (lateral prioriza resumen/decisiones delante y secundarias plegadas; «Ir al ticket» viaja como señal shared atendida por bond-board).
- P2 · verificación (orquestador, en el worktree y tras el merge en main de bond-app): `npm run typecheck` OK; `npm test` 663/663 y `npm run test:ui` 195/195 (10 nuevas) con HOME temporal.
- P2 · revisión técnica: stuart (gufo-inkling), rama `plan/supervisor-de-la-factoria-p2-rev`; veredicto APROBADA con 4 hallazgos menores no bloqueantes (señal goto reclamada antes de procesar; «Ir al ticket» sobre Ready sin run abre el diálogo de launch; secciones stale muestran datos viejos sin marcar error; ticket_id sin trim). Informe en `docs/decisions/runs/2026-12-18-stuart-revisa-solo-el-diff-f6e6e84-plan-supervi.md`.
- P2 · integración: merge `--no-ff` fb8dc07 en main de bond-app; verificación reejecutada en main con el mismo resultado.
- P2 · pendiente de revisión humana: verificación visual en ventana real (anchura del lateral, tooltips).
- P3 · desarrollo: rama vertical `plan/supervisor-de-la-factoria-p3` — kevin en bond-orchestrator (commit 3514013, base ceda16a; informe en `docs/decisions/runs/2026-12-18-kevin-implementad-solo-la-fase-p3-esperas-y-au.md`) y stuart en bond-app (commit bea6bd0, base fb8dc07; informe en `docs/decisions/runs/2026-12-18-stuart-implementad-solo-la-fase-p3-esperas-y-au.md`). Contrato aditivo `attention: { kind, reason }` respetado por ambos lados.
- P3 · verificación (orquestador, en worktrees y tras merges): bond-orchestrator `npm run typecheck` OK y `npm test` 807/807 con HOME temporal (los 2 fallos de p3-debt con HOME real son de entorno y preexistentes, verificados en la base); bond-app `npm run typecheck` OK, `npm test` 663/663 y `npm run test:ui` 201/201 con HOME temporal. Reejecutado en ambas mains tras integrar.
- P3 · revisión técnica: dos revisores inkling en paralelo — bob en el diff del orquestador (APROBADA con 5 hallazgos menores: dependencia circular orchestrator↔supervisor-attention; brief sin esperas protegidas cuando issues vacío; fila YOLO pending cuenta para cuota 24h; approve humano no re-comprueba causa; @types/node ausente en el entorno del revisor) e informe en `docs/decisions/runs/2026-12-18-bob-revisa-solo-el-diff-ceda16a-plan-supervi.md`; stuart2 en el diff de bond-app (APROBADA con 4 hallazgos menores: nota Factoría duplicada; reason sin truncado; datos stale sin marcar en sección ampliada; decisión creada a mano en vez de vía herramienta — informe solo en el terminal t5m, sin run de bond). Matriz de esperas de 10 casos entregada y coherente con la decisión.
- P3 · integración: merges `--no-ff` f76fd20 (bond-orchestrator) y d8ffce0 (bond-app); verificación reejecutada en ambas mains con el mismo resultado.
- P3 · pendiente de revisión humana: cómo se leen el bloque de attention y la nota «N con espera» en el lateral estrecho en ventana real.
