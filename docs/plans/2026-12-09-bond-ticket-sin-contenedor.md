---
name: "2026-12-09-bond-ticket-sin-contenedor"
description: "Bond: tickets que corren en este equipo, sin contenedor (opción «Sin contenedor» en Nuevo ticket), para repo único y hubs, con un clon propio por run y el HOME y los logins de la persona"
created_at: "2026-12-09T10:00:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-12-09T12:00:00Z"
---

# Bond: ticket sin contenedor

## Fuente y revisión

- Identificador del plan: `bond-ticket-sin-contenedor`.
- Fuente: conversación del 2026-12-09 («mejoremos el soporte del ticket dockerless, el alta del ticket ha de ser igual a la del ticket normal, pero sin docker»; aclarado: «que corra en el host sin contenedor»).
- Revisión: `bond-labs-hq/bond-app` `main` (7108673) y `bond-labs-hq/bond-orchestrator` `main` (d104a76, 0.5.0).
- Aprobación: decisiones del usuario el 2026-12-09 (ver «Decisiones»); «sigue con el plan y la fase 1».
- **Convive con el ticket Dockerless de 0.7.0 / Bond 1.3.0** (`host_path`, menú «⋯», una carpeta que ya existe, decisión `tickets-dockerless-en-una-carpeta-del-host`): las ramas lo fusionan y las dos formas siguen. Son excluyentes en un ticket (`host` o `host_path`) y comparten las reglas sin contenedor: tarjeta sin docker exec, túneles, actualizar contenedor ni memoria; pi sin el modelo por defecto de Bond.
- **F1 implementada (2026-12-09), en revisión:** bond-labs-hq/bond-orchestrator#16 y bond-labs-hq/bond-app#19 (ramas `feat/host-tickets`, sobre la memoria por ticket de `main`: sin contenedor tampoco aplica «Memoria GiB»). Verificado con tests unitarios (run real con git y un repo desnudo como origen: clon, rama, git local, canal, entrega, push, PR, borrado) y de integración con hc real en sesión desechable (máquina local, entorno del run en el terminal, cancelar no deja core, máquina ni carpeta). Prueba real (2026-12-09): orquestador de la rama aislado (puerto 6970, datos desechables, core del sandbox) contra un repo privado de usar y tirar (`jmanuelcorral/bond-host-test`): alta con el cuerpo de `validateNewTicket`, run en el host con pi en `bond tui`, `bond-app pr` desde un terminal del run → PR #1 con `chore: bond init` + el trabajo; borrar el ticket cerró la PR, borró la rama remota, la carpeta, la máquina y el core del run. El modelo local de la persona (llamaswap) devolvía 500, así que el trabajo del agente se hizo a mano en su terminal. Pendiente: ver la casilla en la ventana (no hay pantalla sin cabeza en este equipo: falta Weston).
- Aprendido en F1: el `connect` del `--via` local arranca el core del run sin el entorno del script; el orquestador lo arranca antes con `hc server start` y el entorno del run (`HcClient.startSession`). `hc server status` arranca el core si no está: no sirve para comprobar.

## Objetivo

Poder dar de alta un ticket exactamente igual que hoy (repo, hub, desde PR, issue, agente, opciones) marcando una opción más, **«Sin contenedor (en este equipo)»**, y que el run ocurra en el host: clon propio, agentes con el HOME y los logins de la persona, paneles en Bond como siempre, verificación, PR y borrado como en un run con contenedor.

## Estado actual (verificado en el código)

- **Todo run vive en un contenedor** (`internalStartRun`, `orchestrator.ts:5260`): red y volumen propios, `createAndStartContainer`, healthcheck, y todo lo demás por `docker exec` (≈100 llamadas a `dockerClient` y ≈100 rutas fijas: `/workspace/repo`, `/workspace/hub`, `/home/runner`, `/var/run/bond-app`, `/usr/local/bin`).
- **hc**: el run es una máquina `bond-<run>` con `--via 'docker exec -i -u runner … via.sh'` (`hc-client.ts:82`). La app abre los espacios por máquina (`run.hc_machine`), así que tablero, pestañas y paneles no saben si hay contenedor.
- **Canal `bond-app`** (pr, preview, ask/answer/loop): FIFO `/var/run/bond-app/pr.fifo` + ficheros de respuesta, token en `pr.env`; lector `execStream` como root. Solo `bond-app-loop.js` admite `BOND_APP_RUN_DIR`.
- **Entrega**: `TREE_SCRIPT` y `COMMIT_SCRIPT` ya aceptan directorio y bundle; `PUSH_SCRIPT` lee el bundle con `setpriv` (usuario `runner`); `GIT_SETUP_COMMAND` escribe config **global** de git y el helper de credenciales en `$HOME`.
- **Vida del run**: `reconcile` decide por Docker (contenedor Up); `teardownRunResources` para el contenedor, la red y el volumen y olvida la máquina.
- **Ticket**: `docker`, `host_browser`, `compress_context` como columnas con migración (`database.ts:229`), `ticket-repo.ts` create/update/map.
- Probado (2026-12-09, sandbox de hc): `hc machine add --via <script local> --name bond-x --session bond-x --install` funciona; `hc run --on bond-x --cwd <dir>` arranca el terminal en el host; `HC_SESSION=bond-x hc server stop` para ese core.

## Decisiones

1. **Alcance**: repo único **y** hubs (la persona). Por fases: repo único primero.
2. **Código**: un **clon propio por run** en `~/.bond-app/runs/<run>/` (la persona), independiente de sus clones; se borra con el run como el volumen de un contenedor.
3. **Sesiones**: los agentes usan **el HOME real y los logins de la persona** (la persona). Bond no inyecta credenciales de agentes, ni Azure, ni headroom, ni toca la config global de git: las credenciales de git del run van en la config **local** del clon con un helper que lee un fichero 0600 de la carpeta del run.
4. **Máquina de hc por run** con `--via` local y **sesión de core propia** (`bond-<run>`): el core del run no es el de la persona; parar el run para su core sin tocar el de Bond.
5. **Modelo de pi**: sin contenedor, pi usa sus modelos y su modelo por defecto de `~/.pi/agent` (los de Ajustes son los proveedores que Bond inyecta en el contenedor y pueden no existir en el host: así falló la primera prueba real). El alta no manda modelo y el orquestador no aplica el `default_model` de Bond; un `model` explícito por la API sí se respeta.
6. **Opciones que no aplican** sin contenedor y no se mandan: «Docker en el run» (el host tiene su Docker si lo tiene), «Navegador del host» (fase 3: el MCP local sin relay), «Comprimir contexto», «Login de Azure» (ya vale la sesión de `az` de la persona). La API rechaza esas combinaciones con `host: true`.
7. **Seguridad**: sin aislamiento. Un agente sin contenedor puede leer y cambiar todo lo que puede la persona. Aviso en la propia casilla; queda en la memoria de decisiones del orquestador.
8. **Plataformas**: Linux y macOS. Windows rechaza `host: true` con un mensaje claro hasta que tenga su propia fase (FIFO, `sh`).

## Diseño

### Carpeta del run (`run.host_dir`)

```
~/.bond-app/runs/<run>/          0700
  repo/                          el clon (repo único)        · hub/ y repos/ en hubs (F2)
  artifacts/                     artefactos (F3)
  .bond-app/                     lo privado de Bond para este run
    via.sh                       --via de hc: exporta PATH (bin/), BOND_APP_RUN_DIR, entorno del run
    bin/bond-app                 el CLI del run (BOND_APP_SCRIPT, con BOND_APP_RUN_DIR)
    lib/bond-app-loop.js
    run/pr.env pr.fifo pr-*.json canal con el orquestador (0700/0600)
    git-credential, git-credentials.d/<host>
    task.md                      prompt multilínea de pi
    tmp/                         bundles de entrega
```

### Orquestador

- `Ticket.host` (columna + migración, create/update/map) y `Run.host_dir`.
- `src/core/host-run.ts`: la carpeta y sus ficheros, ejecutar en el host (`spawn`, cwd, stdin, timeout), lector del FIFO (el mismo script, local), máquina de hc con sesión propia y su parada.
- `internalStartRun` → `startHostRun` cuando `ticket.host`: valida igual, prepara la carpeta, canal, CLI, clon con el token por stdin, rama, git local, bondificar y `bond sync`, máquina de hc, terminal `gru` en `repo/`, `queued → running`. Los fallos se limpian como hoy (`teardownRunResources`).
- Entrega (`runDelivery`) con el mismo flujo y scripts: `TREE_SCRIPT`/`COMMIT_SCRIPT` con las rutas del host; `PUSH_SCRIPT` sin `setpriv` (en el host no hay otro usuario). Las verificaciones con `timeout` en el host.
- `BOND_APP_SCRIPT` lee `BOND_APP_RUN_DIR` (por defecto `/var/run/bond-app`: el contenedor no cambia).
- `teardownRunResources`: para el lector, los terminales, el core de la sesión del run, olvida la máquina y borra la carpeta.
- `reconcile`: un run sin contenedor está vivo si su carpeta existe; al arrancar vuelve a poner el lector y la máquina si falta; no se le aplica la vigilancia de contenedores.
- Lo que necesita contenedor (túneles, actualizar contenedor, VS Code, artefactos) responde el error de siempre «el run no tiene contenedor»; la app no lo ofrece en estas tarjetas (F3 lo trae al host).

### App (`bond-board`)

- «Nuevo ticket» → Opciones: primera casilla **«Sin contenedor (en este equipo)»**, con su aviso. Marcada: Docker, Navegador del host, Comprimir contexto y Login de Azure salen apagadas con «No aplica sin contenedor». El resumen dice «en este equipo».
- Tarjeta: `host`, `hostDir`; «Shell» abre una pestaña en la carpeta del run (máquina del run); sin «Copiar docker exec», túneles ni «Actualizar contenedor».
- `defaults/AGENTS.md` y `src/SKILL.md` si cambia lo que un agente puede hacer.

## Fases

Cada fase: una PR en `bond-orchestrator` y otra en `bond-app`.

### F1 — Repo único sin contenedor

- Orquestador: todo lo de «Diseño» salvo hubs, loop y extras. Tests unitarios con `FakeHcClient` y la ejecución local real en una carpeta temporal (repo git local como origen); integración con el sandbox de hc.
- App: casilla, validación, tarjeta, traducciones (es/en), tests de `board-models`/`brand`.
- Hecho cuando: un ticket de repo sin contenedor se lanza, el agente trabaja en Bond, «Verificar y PR» abre la PR, y cancelar/borrar no deja carpeta, máquina ni core.

### F2 — Hubs sin contenedor

- `HubSession` con rutas y ejecución por parámetro (no constantes `/workspace/hub`, `/workspace/repos`).
- Análisis (con el HOME de la persona), equipo con motor hc (y herdr), entrega de hub, `nudgeTeam`/`messageTeam`/estado del equipo, modo loop (`loop.env` en la carpeta del run, `BOND_APP_RUN_DIR`).

### F3 — Extras

- Artefactos en `artifacts/`, VS Code en la carpeta local, `bond-app preview` sin túnel (el puerto ya está en el host), relanzar/handoff, detección de atascos de pi con el HOME real, «Navegador del host» con el MCP local.

## Riesgos

- Un agente sin contenedor tiene los permisos de la persona (decisión 6).
- Herramientas: el host necesita `git`, `node`, `bond` y los agentes instalados; el run se bloquea con un motivo claro si falta `git`/`node` o el agente del ticket.
- Dos runs del mismo repo no comparten nada (clon propio), pero sí el HOME: configuraciones globales de agentes que escriban los runs se pisan como cuando la persona abre dos sesiones.
