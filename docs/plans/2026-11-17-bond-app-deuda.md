---
name: "2026-11-17-bond-app-deuda"
description: "Cerrar la deuda viva de bond-app y bond que afecta al uso diario, en cuatro fases verificables"
created_at: "2026-11-17T09:25:34Z"
has_completed_all_phases: true
---

# Deuda de bond-app: equipo `hc`, entrega, orquestador y pulido

## Source and revision

- Plan identifier: `2026-11-17-bond-app-deuda`.
- Source: petición del usuario («prepara el plan de deuda», 2026-11-17) sobre la deuda conocida de [`2026-11-10-bond-app.md`](2026-11-10-bond-app.md) (secciones «Deuda conocida de P1…P7», revisiones y Progress de P8/P9) y los informes de revisión del orquestador.
- Reviewed revision: hub `b46356d`; `bond-app` main `28a594e`; `bond` main `fd31384`.
- Reference repository and branch: hub `bond-hub` (`main`) con los repos de sesión `bond` y `bond-app` (`main`).
- Design baseline: plan `2026-11-10-bond-app.md` (P0–P9 aceptadas), decisiones D16 (regla de parada), D19 (frontend herdr-app), D23 (shell del contenedor).
- Approval: aprobado por el usuario el 2026-11-17 («si, guárdalo y lanza P1»), con D1 y D2 aceptadas.

## Goal

Que los runs de bond-app con equipo `hc` no dependan de `docker exec` para su estado ni dupliquen mensajes, que la entrega aguante fallos transitorios sin saltarse la verificación, que el orquestador tenga tests que demuestren sus guardas, y que el tablero y el setup no muestren detalles a medio acabar.

## Scope and exclusions

Incluye la deuda **vigente** de P1–P9. Ya está resuelta en el código revisado y no entra: M-1, M-2, M-4 y M-1r de P9 (backfill del motor, motor en el formulario, fila del líder, `exec ENV=`), N-1 de P1 (contenedor muerto), M-1 de P3 (re-registro tras reiniciar `hc`), M-3 de P3 (fin del agente a mitad de run), la imagen con `bond` de rama (ahora `BOND_VERSION=1.15.0`) y los bajos del tablero web (obsoleto por D19).

Fuera de este plan: el icono de la ventana (limitación de herdr-app), B-1 de P5 (agente por repo con dos agentes reales; necesita una imagen con más agentes), las ideas aplazadas (bond-app como servicio, JIRA, control de presupuesto), publicar en AUR, los PR #5 de prueba en los sandboxes y los `supersede` de D15/D17/D11 (del usuario).

## Verified context

- `bond-app/src/core/hub-session.ts:440`: `teamOpen` aún ejecuta `docker exec … bond team status --json` al reutilizar el equipo (M-3 de P9).
- `bond-app/src/core/orchestrator.ts:~2000-2040` (`messageTeam`): bucle de `sendText` sin aislar fallos por terminal y `machineNameForRun` fuera del `try` (bajos de P9 r2).
- `bond-app/src/runner/hc-client.ts:~221` (`getMachineTerminals`): `hc ls` + un `hc get` por terminal (N+1).
- `bond-app/src/core/orchestrator.ts:1214,1361`: valor sintético `idle-waiting`.
- `bond-app/app/mods/bond-board/main.js:1090`: el campo «Motor de equipo» se ve también en modo repo.
- `bond-app/app/mods/bond-board/model.js:222`: «agente: vivo (sin estado)».
- `bond-app/src/core/orchestrator.ts:1489`: clave `_hub_` (L-1…L-6 de P5).
- `bond-app/src/server/app.ts:401-416`: `/api/v1/runs/:id/transition` llama a `transitionRun` con cualquier estado que permita la máquina de estados (P4).
- `bond-app/src/runner/github-client.ts:73-85`: crea el PR y, si existe, lo busca; los reintentos de push/PR están por confirmar al empezar P2.
- `bond/cli/team.mts`, `bond/cli/hc.mts`: bajos de P9 r1 (`vouched=true`, `hc()` parsea stderr, orden de `requireHerdr`, `openHc`/`openHcInHub` duplicados).
- `bond/cli/wizard.mts:294-301`, `bond/cli/config.mts:295`: bajos r2-1 y r2-3 de P8.
- Comandos: `bond-app`: `npm run typecheck`, `npm test`, `npm run test:ui`, `npm run test:integration` (con `BOND_APP_E2E_SANDBOX=jmanuelcorral/bond-app-sandbox` y `BOND_APP_E2E_HUB=jmanuelcorral/bond-app-sandbox-hub`, en serie); `bond`: `bun test`.

## Decisions, dependencies, and risks

- D1 — `/transition` solo permite cancelar y las transiciones que no se saltan la verificación ni el PR (usuario, 2026-11-17): [`docs/decisions/2026-11-17-bond-app-transition-solo-permite-cancelar-y-transiciones-que-no-se-saltan-verificacion-ni-pr.md`](../decisions/2026-11-17-bond-app-transition-solo-permite-cancelar-y-transiciones-que-no-se-saltan-verificacion-ni-pr.md).
- D2 — Push y PR: hasta 3 reintentos con espera creciente; agotados, el run pasa a `blocked` con el motivo (usuario, 2026-11-17): [`docs/decisions/2026-11-17-bond-app-reintentos-de-push-y-pr-3-espera-creciente-y-blocked-al-agotarlos.md`](../decisions/2026-11-17-bond-app-reintentos-de-push-y-pr-3-espera-creciente-y-blocked-al-agotarlos.md).
- Regla de parada D16 en cada fase: verificación propia, criterios cumplidos o pendientes con motivo, sin altos; medios y bajos a deuda salvo seguridad o credenciales.
- Agentes: pi (`llamaswap/flash-halogen`) o agy (`gemini-3.8-flash-high`) implementan; revisa otro agente distinto.
- Cada fase empieza confirmando que sus puntos siguen vigentes en el código y descarta (con nota) los ya resueltos.
- Riesgos: los e2e usan los sandboxes privados y `llamaswap` compartido (posibles 429); no tocar contenedores, máquinas `hc`, terminales ni configuración del usuario, ni nada que el agente no haya creado.

## Phases

### P1: equipo `hc` fiable

- Outcome: con el motor `hc`, reutilizar el equipo, consultar su estado y mandarle mensajes no usa `docker exec`, no duplica mensajes y no muestra estados sintéticos; el fallback de `launchTeam` no compite con el líder.
- Owning repository: `bond-app` (y `bond` para sus bajos).
- Dependencies: ninguna.
- Affected contracts: `teamOpen` (`hub-session.ts`), `messageTeam` y `getRunTeamStatus` (`orchestrator.ts`), `getMachineTerminals` (`hc-client.ts`), formulario de nuevo ticket del tablero; en `bond`, `openHc`/`openHcInHub`, `hc()`, herencia de confianza en el motor `hc`.
- Repos: bond-app, bond
- Acceptance criteria:
  1. `teamOpen` con motor `hc` decide la reutilización desde `hcClient`; test con contador de `dockerClient.exec` a cero. Con motor `herdr` se conserva el comportamiento actual.
  2. `messageTeam`: si una terminal falla, las demás reciben el mensaje una sola vez y el error es claro; `machineNameForRun` está dentro del `try`; test que lo demuestra.
  3. `getMachineTerminals` obtiene el estado con `hc ls --json` sin un `hc get` por terminal (salvo que falte el dato), con test.
  4. La interfaz nunca imprime `idle-waiting`: el panel muestra un texto en español coherente con los demás estados.
  5. El campo «Motor de equipo» solo aparece en tickets de modo hub.
  6. M-3 de P7: el fallback de `launchTeam` no ejecuta `bond team` mientras el líder lo está haciendo y `restoreDefaultAgent` no compite con él (guarda o serialización, con test).
  7. `bond`: en el motor `hc`, la confianza heredada sigue la misma regla que la ruta herdr (`!!orchestrator`); `hc()` no parsea stderr como JSON en éxito; el error de `requireHerdr` vuelve a salir antes que el de parseo; `openHc`/`openHcInHub` comparten el cuerpo común. Tests existentes en verde.
- Actions:
  - [x] Confirmar que cada punto sigue vigente; anotar los ya resueltos.
  - [x] Implementar los criterios 1–7 con tests.
  - [x] `bond-app`: typecheck, `npm test`, `npm run test:ui`, `npm run test:integration` (sandboxes, en serie); `bond`: `bun test`. Registrar resultados reales.
  - [x] Presentar evidencia y parar para revisión.
- Verification: en cada worktree, los comandos de arriba en verde; e2e de hub con motor `hc` en verde; sandboxes limpios al acabar.
- Risks and recovery: el cambio de `teamOpen` afecta al relanzamiento y la recuperación de runs; mantener la ruta `docker exec` como último recurso si `hc` no responde.
- Deuda que deja (bajos/medios de la revisión, no bloquean):
  - `CHECK_TEAM_RUNNING_SCRIPT` duplica a mano `isBondTeamArgv` (`hub-session.ts`); los tests cubren la copia TS, no el guion del contenedor. Generarlo desde la función o probar el guion plano.
  - La guarda solo ve un `bond team` ya en ejecución: queda la carrera del líder que aún no ha hecho `exec` (M-1 r1) y un `bond team status/prompt` fugaz puede retrasar un intento del fallback.
  - Mocks de `p1-debt.test.ts` detectan la guarda por subcadenas (`node -e`, `/proc`): frágiles.
  - La rama `bond-team` del binario no existe hoy; solo tiene test unitario.
  - En `bond`, `--base` afecta ahora también a los worktrees del hub; el campo de motor sigue visible en modo «lista» del tablero.

### P2: entrega robusta

- Outcome: un fallo transitorio de push o PR no bloquea el run al primer intento, un PR existente se recupera, lo verificado es lo commiteado y no hay forma de saltarse verificación ni PR por la API.
- Owning repository: `bond-app`.
- Dependencies: ninguna (independiente de P1; se ejecuta después por ser una rama vertical por vez).
- Affected contracts: `delivery.ts`, entrega en `orchestrator.ts`, `github-client.ts`, `POST /api/v1/runs/:id/transition`, motivo de `blocked`, tablero (destinos de push).
- Repos: bond-app
- Acceptance criteria:
  1. D2: push y PR reintentan hasta 3 veces con espera creciente; agotados, `blocked` con motivo; un PR ya abierto para la rama se enlaza al run en lugar de fallar.
  2. LOW-4: un cancel entre push y PR deja la rama o el PR enlazados al run.
  3. LOW-5: el motivo de `blocked` se limpia al salir de ese estado.
  4. MEDIUM-2: la verificación corre sobre el árbol exacto que se commitea (sin ventana con el agente vivo), o el commit se rechaza si el árbol cambió tras verificar.
  5. D1: `/transition` solo permite cancelar y las transiciones que no se saltan verificación ni PR; el resto da 4xx con mensaje.
  6. B-2 de P5: antes de lanzar y antes de entregar un run de hub existente, el tablero muestra los destinos de push que fija su `hub.toml`.
- Actions:
  - [x] Confirmar vigencia de cada punto.
  - [x] Implementar con tests unitarios por caso (fallos simulados de push/PR, cancel intermedio, árbol cambiado, transiciones prohibidas).
  - [x] typecheck, `npm test`, `npm run test:ui`, `npm run test:integration` (sandboxes, en serie). Registrar resultados.
  - [x] Presentar evidencia y parar para revisión.
- Verification: suites en verde; e2e de entrega contra `bond-app-sandbox` y el hub de prueba; sandboxes sin PRs ni ramas sobrantes.
- Risks and recovery: los reintentos no deben duplicar PRs ni empujar dos veces objetos distintos; mantener la regla de P4 de que root decide qué objeto se empuja.
- Deuda que deja (revisión pi r1, bajos; los medios pasan a P3 criterio 7):
  - D2 leído como 3 intentos en total (inicial + 2 reintentos); el test no demuestra que la espera crezca; `delays[attempt-1] ?? 1000` es código muerto.
  - El PR se reintenta también ante errores no transitorios (401/403/404, validación); `shouldRetryPush` decide por subcadenas del mensaje (mejor por `PUSH_EXIT`).
  - Un verify que genera ficheros no ignorados bloquea siempre la entrega (exit 9): documentarlo en el campo verify.
  - `blocked → failed` sin motivo pierde el motivo original del bloqueo.
  - Un cancel durante la espera del backoff dispara un intento más contra un run muerto.
  - Tablero: sin test del fallback `ticket.repos` de `hubPushDestinations`; «Lanzar» de un hub aún sin crear no muestra destinos; lista repos que la entrega filtraría.

### P3: robustez del orquestador y tests

- Outcome: las guardas de concurrencia están demostradas por tests, los estados terminales y códigos de error son correctos y el e2e del agente de hub es estable.
- Owning repository: `bond-app`.
- Dependencies: ninguna.
- Affected contracts: `orchestrator.ts` (arranque, cancel, barridos, rotación de clave), `hub.ts`/`hub-session.ts` (`unblockHub`, `check()`), códigos HTTP de `src/server/app.ts`, tests.
- Repos: bond-app
- Acceptance criteria:
  1. `orchestrator-concurrency.test.ts` usa un Docker falso con demoras que lista contenedores y demuestra `startingRuns`, `inFlightTerminations` e `isReconciling`.
  2. L2: un arranque que falla durante un cancel termina `cancelled`.
  3. Los códigos de estado HTTP salen del tipo de error, no del texto.
  4. Barrido de redes con periodo de gracia; timeout de `queued` desde `created_at`; la rotación de clave fallida se reintenta en la siguiente pasada; `startRun` filtra las opciones.
  5. P5 L-1…L-6: nombres de repo validados en `unblockHub`; sin colisión posible con `_hub_`; `check()` con `teamAgent` por defecto correcto; el agente de hub no depende de que el agente del ticket sea pi; notas de análisis sin repetir; el hub creado desde una lista tiene destino de entrega o se avisa.
  6. El e2e «criterio 3 (agente de hub)» no depende de la respuesta libre del LLM y pasa 3 de 3.
  7. Guarda de MEDIUM-2 completa (medios de la revisión de P2): si falla la captura del árbol con `verify_commands` no vacío, el run se bloquea en vez de entregar sin comparar (M-1); el commit se crea desde el árbol verificado (`commit-tree` o índice temporal), sin que el índice compartido con el agente pueda interponerse (M-2); el «flip-flop» del árbol durante la verificación se cierra o queda documentado como límite (M-3). Con tests.
- Actions:
  - [x] Confirmar vigencia de cada punto.
  - [x] Implementar con tests.
  - [x] typecheck, `npm test`, `npm run test:ui`, `npm run test:integration` (sandboxes, en serie; el e2e del criterio 6 tres veces). Registrar resultados.
  - [x] Presentar evidencia y parar para revisión.
- Verification: suites en verde y el e2e del criterio 6 estable.
- Risks and recovery: cambiar códigos HTTP puede afectar al tablero; revisar sus llamadas.- Vigencia: la cláusula del criterio 4 «la rotación de clave fallida se reintenta en la siguiente pasada» es obsoleta: bond-app ya no rota claves (era del SSH de P1; la columna `ssh_private_key` se eliminó en la migración). Se descarta sin código.
- Deuda que deja (revisiones pi r1/r2, bajos):
  - Con sparse-checkout/skip-worktree activado por el agente, el índice temporal sembrado desde HEAD commitea el borrado de las entradas ausentes del worktree.
  - La rama `cancelled` de `cancellationRequested` en el arranque es seguro de futuro (hoy inalcanzable): comentarlo.
  - `req.destroy()` tras el 413 puede mandar RST antes de que un cliente lento lea la respuesta.
  - Un test que falla antes de `orchestrator.stop()` deja handles abiertos hasta el timeout global.
  - Sin test: 400 por `JsonParseError`/`ValidationError` del handler global (B-2) y guardas M-1/M-3 de la ruta hub (B-7, que además cuenta el fallo de captura como fallo de verificación en vez de bloquear directo).
  - La pasada de arranque borra redes huérfanas sin gracia (B-4, sin nota); `RunRepository.update` acepta `created_at` solo por un test (B-6); `update-ref` sin CAS y el índice del agente queda obsoleto tras la entrega (B-8); el e2e del criterio 6 sigue con `skip` por `piConfig()` (B-10).

### P4: pulido visual y de setup

- Outcome: el tablero no muestra textos a medio acabar y el setup de `bond` acepta `~` y documenta su comportamiento.
- Owning repository: `bond-app` y `bond`.
- Dependencies: P1 aceptada (toca el tablero que cambia P1).
- Affected contracts: `app/mods/bond-board/*`, lanzador XDG de `bond-app`; `bond/cli/wizard.mts`, `bond/cli/config.mts`, documentación de `bond app`.
- Repos: bond-app, bond
- Acceptance criteria:
  1. Tarjetas y panel: nombres de repo sin acortar de más; sin «hub: hub» repetido; sin «agente: vivo (sin estado)»; columnas vacías con borde discontinuo como el diseño (`bondv2/design/kanban.html`).
  2. El filtro de texto persiste entre reinicios como los de repo y agente.
  3. El lanzador comprueba symlinks en los directorios intermedios de las rutas XDG.
  4. `bond`: el wizard expande `~` en la ruta de bond-app; se documenta que con `default_command = "app"` los flags globales sueltos se rechazan; se elimina `process.env.BOND_HOME || CONFIG_DIR`.
- Actions:
  - [x] Confirmar vigencia de cada punto.
  - [x] Implementar con tests (`test:ui` y `bun test`).
  - [x] `bond-app`: typecheck, `npm test`, `npm run test:ui`, `herdr-app check` de los mods; `bond`: `bun test`. Registrar resultados.
  - [x] Presentar evidencia, capturas del tablero, y parar para revisión.
- Verification: suites en verde; capturas del tablero en claro y oscuro; prueba manual del usuario en su ventana.
- Risks and recovery: no tocar la ventana, configuración ni layout del usuario al probar.- Vigencia: la expansión de `~` del wizard es obsoleta: desde bond 1.16.0 (`04aaeae`) el wizard ya no pide la ruta de bond-app (es dependencia directa). Se descarta sin código.
- Capturas: no se hicieron; no hay display aislado (sin Xvfb) y no se usa la ventana del usuario. Queda la prueba manual del usuario con la próxima release de bond-app.
- Deuda que deja (revisión pi r1, bajos):
  - `cleanRepoChips` aún puede dejar sufijos de una letra (`a, b`); la tarjeta sin estado hc muestra `run: running` (inglés en UI en español); el placeholder de columna vacía usa fuente sans y `p(16)` frente a mono y `p-6` del diseño.
  - La sincronía del filtro de texto entre barra de título y tablero es por timer (~1 s); `FILTER_KEY` está duplicada como literal en los dos mods.
  - Si `~/.local/share` es un symlink legítimo, el lanzador rechaza instalar aunque se use `--force`: documentar o relajar.
  - `bond` `test/app.test.mts` depende de que ningún test anterior del proceso cargue `config.mts`.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | accepted (D16; pi r1 rechaza por A-1, r2 acepta sin altos) | rama `plan/bond-app-deuda-p1` integrada por fast-forward: bond `73fd4c7`, bond-app `502ff89`+`7e96390`. bond `bun test` 788/788; bond-app typecheck OK, unit 168/168, ui 47/47, integración 37 + 2 omitidos, sandboxes limpios. Runs `docs/decisions/runs/2026-11-17-kevin-…` y `…-stuart-…` |
| P2 | implemented | passed | accepted (D16; pi r1 acepta sin altos, M-1..M-3 a P3) | bond-app `22c41fe` integrado por fast-forward en `main`. Typecheck OK, unit 183/183, ui 47/47, integración 37 + 2 omitidos, sandboxes limpios. Run `docs/decisions/runs/2026-11-17-kevin-use-the-plan-execute-skill-to-implement-2.md` |
| P3 | implemented | passed | accepted (D16; pi r1 rechaza por A-1 —índice temporal vacío borraba ficheros trackeados-ignorados—, r2 acepta sin altos) | bond-app `677ad39`, `ec32c5a`, `178515e` integrados por fast-forward en `main`. Typecheck OK (falló en `677ad39` por los fakes, corregido en `ec32c5a`), unit 199/199, ui 47/47, integración 37 + 2 omitidos, e2e del criterio 6 3/3 (y 3/3 de kevin), sandboxes limpios. Runs `docs/decisions/runs/2026-11-17-kevin-use-the-plan-execute-skill-to-implement-3.md` y `…-kevin-review-round-1-of-p3-rejected-full-repor.md` |
| P4 | implemented | passed | accepted (D16; pi r1 acepta sin altos ni medios) | bond-app `be648fd` y bond `0c72a99` integrados por fast-forward en `main`. bond `bun test` 789/789; bond-app typecheck OK, unit 199/199, ui 49/49, `herdr-app check` de los 6 mods OK. Sin capturas (sin display aislado). Runs `docs/decisions/runs/2026-11-18-kevin-use-the-plan-execute-skill-to-implement.md` y `…-stuart-…` |

## Next step

Plan completado: P1–P4 aceptadas e integradas y publicadas el 2026-11-18 en `@jmanuelcorral/bond-app` 0.1.4 (`294aba4`, tag `v0.1.4`) y `@jmanuelcorral/bond` 1.16.4 (`8603120`, tag `v1.16.4`; packaging `56a9b4a`), aprobadas por el usuario en el staging de npm; tap de Homebrew `83c6f9b` verde en macOS arm64, macOS Intel y Ubuntu. Pendiente: prueba manual del tablero en la ventana del usuario. La deuda baja anotada en cada fase queda para un plan futuro.

## Evidence and tracking

Sin issues en GitHub. Este plan es la fuente de verdad local; el progreso vive en la tabla de arriba.

## Optional handoff to another skill

El plan no se autoriza a sí mismo. Para cada fase, pasar a `plan-execute`/`plan-team`: objetivo, revisión, fase, contratos, criterios, dependencias, comprobaciones y la aprobación del usuario con su cita.
