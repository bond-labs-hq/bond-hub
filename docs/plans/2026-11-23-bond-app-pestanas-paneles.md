---
name: "2026-11-23-bond-app-pestanas-paneles"
description: "Cada run vivo en su propio espacio de herdr-app, con PESTAÑAS y PANELES nativos, ida y vuelta estable y ocultar sin matar"
created_at: "2026-11-23T15:32:02Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-23T16:18:27Z"
---

# Pestañas y paneles del run sobre espacios nativos de herdr-app

## Fuente y revisión

- Identificador del plan: `bond-app-pestanas-paneles`.
- Fuente: conversación del 2026-11-23 («la gestión de pestañas/paneles es un desastre»; captura en modo PANELES; «si paso a panel, y luego a pestañas se rompen»; «si alguien cierra una pestaña, luego ya no hay forma de volver a reconectar»).
- Revisión revisada: bond-app `main` (`010a7a6`) con cambios locales sin commit (Ajustes «Orquestador», barra de título, Dockerfile).
- Repositorio y rama de referencia: hub `bond-hub`, rama `main`.
- Base del diseño: `docs/plans/2026-11-23-bond-app-agentes-modos-view.md` (C1–C9), al que este plan sustituye en parte.
- Aprobación: el usuario eligió las opciones recomendadas de E2, E4 y E5 y dijo «guarda y ejecuta P1» (2026-11-23).

## Objetivo

Cada run vivo se ve en herdr-app como su propio espacio, con sus agentes (orquestador y delegados): en PESTAÑAS, una pestaña por agente; en PANELES, una pestaña dividida en paneles (máx 4, orquestador primero). Cambiar de modo cuantas veces se quiera deja siempre la misma vista; ocultar un agente nunca lo mata y siempre se puede volver a traer desde el panel Agentes.

## Alcance y exclusiones

Cambia: `bond-board` (selección de run → espacio del run), `bond-agents` (reconciliador deseado-contra-real, modo por run, ocultos, «Sincronizar»), `bond-tabs` (× de pestaña de agente = ocultar), instalador (limpieza de `bond-runterm`), README.

Se conserva: C7 (solo agentes de código cuentan como agentes), el régimen D7 de credenciales, la API del orquestador.

Excluido: interceptar o reasignar el cierre nativo de herdr-app (atajo/menú); relanzar agentes muertos.

## Contexto verificado

- `bond-board` `selectCard` (`app/mods/bond-board/main.js`): selecciona un espacio solo si ya existe uno con `machine === run.hc_machine` (`spaceForCard`); si no, `terminal.show` de `t1` sobre el panel activo, que puede ser una shell del host (captura del 2026-11-23: pestaña «1», `jose@rose`).
- `bond-agents` (`app/mods/bond-agents/main.js`): `planViewActions` aparca todo lo kept del run al pasar a PANELES (incluido `/t1`) y en PESTAÑAS solo re-keep delegados (excluye `/t1`): al volver de PANELES el orquestador no vuelve. `getRunKeptAddresses` da por kept todo lo que hay en `autoMirror`, aunque su pane ya no exista: una pestaña cerrada nunca se recupera.
- PANELES escribe un bloque `bond-runterm` (peso 2) en `layouts/bond.json` dentro de `console`, junto a `main` (peso 3), que sigue mostrando la pestaña activa; el layout instalado diverge y `app:install` pide `--force`.
- Estado repartido: `shared(bond.agents.panels)` (un solo run a la vez), `shared(bond.agents.mirrored)`, el fichero del layout. Nada se contrasta con `panes()`.
- `herdr-app commands` (0.1.16): `tab.close` «Close a tab and end its terminals»; `pane.close` «Close a pane and end its terminal»; `terminal.keep {terminal, place?}` «a new tab, or right/down»; `terminal.park` «its pane goes, it keeps running»; `space.new {name?, folder?, tab?, argv?, task?, machine?, focus?}`.
- `bond-tabs` ya oculta la × en pestañas de run (`isRunSpace`), pero la barra/atajos nativos de herdr-app pueden cerrarlas.
- Comandos: `npm run typecheck`, `npm test`, `npm run test:ui` (en `repos/bond-app`); pruebas con hc en sesión propia (`tests/helpers/hc-sandbox.ts`), nunca contra la del usuario.

## Decisiones, dependencias y riesgos

- E1+E3 — Espacio propio por run y reconciliador deseado-contra-real con modo por run (usuario, 2026-11-23): `docs/decisions/2026-11-23-cada-run-vivo-se-ve-en-su-propio-espacio-de-herdr-app-con-un-reconciliador-deseado-contra-real.md` (accepted).
- E2 — PANELES con divisiones nativas en una pestaña «agentes», sin reescribir el layout (usuario, 2026-11-23): `docs/decisions/2026-11-23-paneles-con-divisiones-nativas-en-una-pestana-agentes-del-espacio-del-run-sin-reescribir-el-layout.md` (accepted).
- E4+E5 — Ocultar = `terminal.park`, vuelve solo con «Sincronizar Terminal»; el cierre nativo se documenta y, si muere `t1` con el ticket vivo, el run pasa a Waiting con aviso; sin rebind (usuario, 2026-11-23): `docs/decisions/2026-11-23-ocultar-un-agente-lo-aparca-sin-matarlo-y-solo-vuelve-con-sincronizar-terminal.md` (accepted).
- E6 — Se mantiene C7 (solo agentes de código).
- E7 — La altura de la barra de título pasa a 36 px por petición del usuario del 2026-11-23; sustituye C9 (44 px).
- Sustituye C2, C3, C5, C6 y C9 de `2026-11-23-bond-app-agentes-modos-view`.
- Riesgo: primitivas de herdr-app con semántica distinta a la esperada (destino de `terminal.keep`, `space.new` con terminal extra, `park`+`keep` que pierda la sesión) → P1 empieza con un spike en sesión hc propia y para si algo no cuadra.
- Riesgo: layouts ya modificados con `bond-runterm` en instalaciones existentes → P2 los limpia en el instalador.

## Fases

### P1: Espacio propio por run, PESTAÑAS fiable y ocultar sin matar

- Resultado: seleccionar un run vivo muestra su espacio con `t1` como primera pestaña y una pestaña por delegado vivo; ocultar un agente lo aparca vivo; «Sincronizar Terminal» lo trae de vuelta.
- Repositorio: bond-app.
- Dependencias: ninguna.
- Contratos afectados: `bond-board` `selectCard` (espacio del run en vez de `terminal.show`); `bond-agents` reconciliador (E3), filas ocultas y «Sincronizar»; `bond-tabs` (× de pestaña de agente = ocultar); README.
- Repos: bond-app.
- Criterios de aceptación:
  - Seleccionar el ticket muestra el espacio del run con `t1` como primera pestaña, independientemente de la pestaña activa antes.
  - Un delegado nuevo aparece como pestaña solo; uno que muere desaparece.
  - Ocultar un agente lo deja vivo (`hc ls`) y fuera de la vista tras varios refrescos; «Sincronizar» lo devuelve con su sesión intacta.
  - Cambiar de run o volver al kanban no deja pestañas sueltas de otros runs.
  - Si muere `t1` con el ticket vivo, el run pasa a Waiting con aviso (o se documenta que ya lo hace el supervisor).
- Acciones:
  - [x] Spike en sesión hc propia: destino de `terminal.keep {place:"tab"}` respecto al espacio mostrado/su máquina; `space.new {machine}` sin terminal extra; `park`→`keep` conserva la sesión; `tab.close` mata la terminal. Si algo no cuadra, parar y replantear E1/E2.
  - [x] Implementar E1, E3 (modo PESTAÑAS) y E4 con modelo puro testeado por tablas (deseado vs real).
  - [x] `npm run typecheck`, `npm test`, `npm run test:ui` con salidas.
  - [ ] Evidencia y parada para revisión (pendiente: prueba manual del usuario en la preview).
- Verificación: en `repos/bond-app`, `npm run typecheck && npm test && npm run test:ui`; prueba manual en la preview (run pi que delega en agy) con checklist y capturas.
- Riesgos y recuperación: si `terminal.keep` no puede apuntar al espacio del run, alternativa a valorar con el usuario: etiquetas `herdr.space`/`herdr.tab` en las terminales (bond team `--label`).

### P2: PANELES con divisiones nativas e ida y vuelta estable

- Resultado: PANELES es una pestaña «agentes» del espacio del run con `t1` y hasta 3 delegados en divisiones nativas; el layout instalado no se toca.
- Repositorio: bond-app.
- Dependencias: P1.
- Contratos afectados: `bond-agents` (modo por run, se elimina `applyPanelLayout`/`bond-runterm`); instalador (limpia `bond-runterm`); README.
- Repos: bond-app.
- Criterios de aceptación:
  - PANELES muestra la pestaña «agentes» con `t1` a la izquierda y hasta 3 delegados, ocupando el área de la consola.
  - PESTAÑAS → PANELES → PESTAÑAS repetido 5 veces deja la vista exactamente igual, con `t1`.
  - Con 5 o más agentes, los que no caben siguen en el panel y «Sincronizar» abre uno como pestaña aparte.
  - `app:install` sin `--force` funciona tras usar PANELES.
  - Dos runs pueden tener modos distintos a la vez.
- Acciones:
  - [x] Implementar E2 y la limpieza del instalador, con tests.
  - [x] `npm run typecheck`, `npm test`, `npm run test:ui` con salidas.
  - [ ] Evidencia y parada para revisión (pendiente: prueba manual del usuario en la preview).
- Verificación: los tres comandos; prueba manual del ciclo de modos en la preview.
- Riesgos y recuperación: si `terminal.keep` right/down no permite componer 4 paneles estables, documentarlo y proponer otra disposición antes de seguir.

### P3: Cabecera de panel como la de herdr-app (añadida por el usuario el 2026-11-23)

- Resultado: cada panel del layout bond lleva la cabecera de herdr-app (icono del programa, nombre del agente y de su terminal, carpeta, estado, botones dividir/ampliar/cerrar al pasar el ratón); en un agente de run la × oculta (E4) en vez de `pane.close`.
- Repositorio: bond-app. Dependencias: P2. Repos: bond-app.
- Contratos afectados: mod nuevo `bond-pane`; `layouts/bond.json` (`main.content.pane.header`, `lone`).
- Criterios de aceptación: la cabecera se pinta con icono, «agy · tester-1», carpeta y estado; la × de un agente de run lo aparca y lo marca oculto; en shells cierra.
- Acciones:
  - [x] Mod `bond-pane` (modelo puro testeado), cabecera en el layout, tests.
  - [x] `npm run typecheck`, `npm test`, `npm run test:ui` con salidas; captura en ventana aislada.
  - [ ] Evidencia y parada para revisión (prueba manual del usuario).
- Verificación: los tres comandos; captura de la cabecera en la sandbox.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | bond-app `3ebd0e7`: typecheck ✓, `npm test` 334/334 ✓ (índice aislado), `npm run test:ui` 86/86 ✓; spike 2026-11-23 (ver Evidencia); prueba manual pendiente |
| P2 | implemented | passed | pending | arreglo en bond-app `1e543c5`: la base de la rejilla (orquestador) nunca se aparca —herdr-app cerraba el espacio vacío y los agentes quedaban invisibles—, el espacio del run se rehace si desaparece y `bond-init` no se cierra si contiene un agente; bond-app `7304a4a`: typecheck ✓, `npm test` 338/338 ✓, `npm run test:ui` 90/90 ✓ (tabla de `planPanels`, simulación PESTAÑAS→PANELES→PESTAÑAS, layout antiguo sin `--force`); `app:install` sin `--force` sobre el layout real del usuario con un `bond-runterm` → idéntico al del repo; prueba manual pendiente |
| P3 | implemented | passed | pending | bond-app `1e543c5`: typecheck ✓, `npm test` 338/338 ✓, `npm run test:ui` 95/95 ✓; captura en sandbox: «Antigravity · agyreal», `/home/runner`, «Te necesita» |

## Siguiente paso

Revisión de P1, P2 y P3: prueba manual en la preview (orquestador reiniciado para cargar E5): espacio del run, delegado como pestaña, Ocultar/Sincronizar, y el ciclo PESTAÑAS↔PANELES varias veces con 2–4 agentes.

## Evidencia y seguimiento

Spike de P1 (2026-11-23), ventana herdr-app aislada (`HERDR_APP_HOME`, `HC_SESSION=bhaspike`, XDG en /tmp) y contenedor desechable de `bond-app-runner:p7` como máquina:

- `space.new {machine}` crea una terminal extra (shell `t3`) en la primera pestaña → se crea con `tab: "bond-init"` y se cierra cuando el orquestador tiene su pestaña.
- `terminal.keep {place:"tab"}` cae en el espacio mostrado y falla en otro de otra máquina («A terminal's pane must stay on its own machine») → solo se hace keep con el espacio del run a la vista; «Sincronizar» lo muestra antes.
- `keep` de algo ya kept no duplica; `park`→`keep` conserva la sesión (misma salida en `hc read`).
- `tab.close` termina la terminal (desaparece de `hc ls`) → E4/E5 confirmadas.
- `pane.focus {terminal}` cambia de espacio y pestaña; la pestaña toma el nombre de la terminal; `keep {place:"right"}` divide la pestaña enfocada (base de P2).

Hallazgo fuera del plan inicial, cubierto por E5: con salida distinta de 0, `checkAgentExits` hacía `terminateRun(failed, agent_exited)` y destruía el contenedor; ahora el run pasa a Waiting y `checkAgentWaiting` no lo devuelve a running.

Spike de P2 (2026-11-23), misma sandbox con 5 terminales en la máquina: `keep t1 tab`, `focus t1`, `keep t2 right`, `focus t1`, `keep t3 down`, `focus t2`, `keep t4 down` encadenados sin esperas dan una rejilla 2×2 correcta (captura en la sandbox). `park` seguido de `keep {tab}` de la misma terminal en el mismo pase NO es fiable (una terminal se quedó sin pestaña y el orden cambió) → el reconciliador aparca en un pase y trae en el siguiente.

Incidente del 2026-11-23 (agy «se cierra solo»): en el run real, `t2` (46 min) y `t6` (15 s) acabaron con `reason: killed` (cierre desde la ventana o `terminal.kill`); no se reprodujo con nuestras primitivas en la sandbox (ni park, ni rejilla, ni `tab.close` de `bond-init` con un hijo de `t1`). Sí se encontró que el primer pase de PANELES aparcaba también al orquestador, herdr-app cerraba el espacio vacío y los agentes quedaban vivos pero invisibles (`herdr-app ls`: `spaces: []`). Corregido (ver fila P2) y se añadió la protección de `bond-init`.
