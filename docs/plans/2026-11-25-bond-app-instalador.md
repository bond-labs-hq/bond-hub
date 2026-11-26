---
name: "2026-11-25-bond-app-instalador"
description: "Un instalador de bond-app que deja todo funcionando con un comando (requisitos, herdr-app y hc, bond, mods, datos, orquestador como servicio y asistente), con doctor, update y uninstall, en Linux, macOS Apple Silicon y Windows"
created_at: "2026-11-25T15:24:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-26T09:00:00Z"
---

# Instalador de bond-app

## Fuente y revisión

- Identificador del plan: `bond-app-instalador`.
- Fuente: conversación del 2026-11-25 («Si instalamos bond-app, quiero el setup la primera vez que arrancamos»; «quiero un instalador para que todo funcione correctamente»; «¿por qué windows queda fuera?»).
- Revisión revisada: bond-app `main` en `0b4f5d6`; bond 1.16.8; herdr-app 0.1.18, hc 0.1.22 y herdr 0.9.5 en sus canales oficiales.
- Aprobación: «sí, inclúyelo; acepto tus recomendaciones y guarda el plan» (usuario, 2026-11-25), sobre la propuesta con Windows incluido y las recomendaciones de Node, Docker, servicio e imagen.

## Objetivo

Desde una máquina con Node y Docker, un solo comando (`npx -y @jmanuelcorral/bond-app@latest setup`) deja bond-app funcionando: comprueba los requisitos y dice cómo arreglar lo que falte, instala o actualiza herdr-app, hc, bond y bond-app, instala el layout, los mods y los temas, prepara `~/.bond-app`, deja el orquestador como servicio de usuario y abre herdr-app con el asistente. `bond-app doctor` diagnostica sin tocar nada; `update` y `uninstall` completan el ciclo. Funciona en Linux, macOS Apple Silicon y Windows.

## Alcance y exclusiones

- En: comandos `setup`, `doctor`, `service`, `update` y `uninstall` del binario `bond-app`; aviso de setup en el primer `bond-app` sin argumentos; canal `bond-app pr` por HTTP; paso opcional de Azure DevOps y Jira en el asistente y estado de `doctor` en Ajustes; soporte de Windows; documentación y versión.
- Se conserva: `bond-app start` en primer plano, `bond-app install`/`open`/`status`, el asistente actual (Agentes → GitHub → Imagen), el modelo de credenciales (D7: nunca por `-e`, argumentos ni imagen) y la máquina de un solo usuario (D18).
- Fuera: instalar Node o Docker, usar sudo o tocar grupos del sistema (se guía con el comando exacto); construir la imagen desde `setup` (es del asistente); Mac Intel mientras herdr-app no publique `macos-x86_64`; publicar en npm o AUR sin petición expresa.

## Contexto verificado

- Instalación hoy: `npm install -g @jmanuelcorral/bond-app` y después `bond-app install` (layout, mods y temas en `~/.config/herdr-app`), `bond-app start` (primer plano, datos en `~/.bond-app`) y `bond-app open` (README, «Arrancar y CLI bond-app»). `bond app` de bond hace esos tres pasos. Lanzador opcional `.desktop` en XDG (`src/cli.ts:361`).
- Requisitos: Node `>=22.15.0` (`package.json` engines); herdr-app ≥ 0.1.12 y hc ≥ 0.1.17 (`src/runner/hc-client.ts:32-33`, comprobados solo en `scripts/app-install.ts`); Docker en el anfitrión; bond CLI; la imagen `bond-app-runner` (unos 4 GB; receta en la etiqueta `dev.bond-app.recipe`).
- Asistente en la app: `GET /api/v1/setup` da `complete`/`setup_done`; `bond-board` abre el asistente (Agentes → GitHub → Imagen) mientras `!complete && !setup_done` (README, W-P1/W-P2). Azure DevOps y Jira solo se configuran en Ajustes.
- Canales oficiales: `releases.herdr.dev/app/latest.json` (herdr-app 0.1.18: `linux-x86_64`, `linux-aarch64`, `macos-aarch64`, `windows-x86_64`), `releases.herdr.dev/core/<v>/manifest.json` (hc 0.1.22: los cuatro más `macos-x86_64`), `herdr.dev/latest.json` (herdr 0.9.5, con Windows); `herdr.dev/install.sh` instala solo el binario `herdr` con sha256. Cómo se instalan herdr-app y hc de forma oficial está por confirmar (P1).
- Dependencias de Unix en bond-app: socket Unix por run en `os.tmpdir()` montado en el contenedor para `bond-app pr` (`src/core/orchestrator.ts:3388-3396`); permisos `0o600`/`0o700` del token, la base de datos y el log (`src/config.ts:82-96`, `src/db/database.ts:10-24`, `src/cli.ts:221`); carpeta de herdr-app fija en `~/.config/herdr-app` (`src/cli.ts:422`); lanzador XDG.
- El repo de bond-app es privado (la release no lleva procedencia por eso); el paquete de npm es público.

## Decisiones, dependencias y riesgos

- D1 — Instalador: `bond-app setup` idempotente con entrada por `npx`, más `doctor`, `update`, `uninstall` y aviso en el primer arranque (usuario, 2026-11-25) [`2026-11-25-instalador-de-bond-app-bond-app-setup-idempotente-con-entrada-por-npx`](../decisions/2026-11-25-instalador-de-bond-app-bond-app-setup-idempotente-con-entrada-por-npx.md)
- D2 — No instala Node ni Docker: comprueba y guía con el comando exacto, sin sudo (usuario, 2026-11-25) [`2026-11-25-el-instalador-no-instala-node-ni-docker-comprueba-y-guia`](../decisions/2026-11-25-el-instalador-no-instala-node-ni-docker-comprueba-y-guia.md)
- D3 — herdr-app y hc desde sus canales oficiales con sha256 verificado (usuario, 2026-11-25) [`2026-11-25-herdr-app-y-hc-desde-sus-canales-oficiales-con-sha256-verificado`](../decisions/2026-11-25-herdr-app-y-hc-desde-sus-canales-oficiales-con-sha256-verificado.md)
- D4 — El orquestador como servicio de usuario por defecto (usuario, 2026-11-25) [`2026-11-25-el-orquestador-corre-como-servicio-de-usuario-por-defecto`](../decisions/2026-11-25-el-orquestador-corre-como-servicio-de-usuario-por-defecto.md)
- D5 — La imagen se construye en el asistente, no en `setup` (usuario, 2026-11-25) [`2026-11-25-la-imagen-del-runner-se-construye-en-el-asistente-de-la-app`](../decisions/2026-11-25-la-imagen-del-runner-se-construye-en-el-asistente-de-la-app.md)
- D6 — `bond-app pr` por HTTP local con token por run en vez de socket Unix (usuario, 2026-11-25) [`2026-11-25-el-canal-bond-app-pr-pasa-de-socket-unix-a-http-local-con-token-por-run`](../decisions/2026-11-25-el-canal-bond-app-pr-pasa-de-socket-unix-a-http-local-con-token-por-run.md)
- D6b — Sustituye a D6 tras probarla: `bond-app pr` va por `docker exec` con un FIFO en el contenedor, sin red (en la máquina del usuario, con `ufw` activo, el contenedor no llega al anfitrión por HTTP) (usuario, 2026-11-25) [`2026-11-25-el-canal-bond-app-pr-va-por-docker-exec-fifo-en-el-contenedor-sin-red`](../decisions/2026-11-25-el-canal-bond-app-pr-va-por-docker-exec-fifo-en-el-contenedor-sin-red.md)
- D7 — Plataformas: Linux, macOS Apple Silicon y Windows nativo en fase propia (usuario, 2026-11-25) [`2026-11-25-plataformas-del-instalador-linux-macos-apple-silicon-y-windows`](../decisions/2026-11-25-plataformas-del-instalador-linux-macos-apple-silicon-y-windows.md)
- D8 — Paso opcional de Azure DevOps y Jira en el asistente y estado de `doctor` en Ajustes (usuario, 2026-11-25) [`2026-11-25-el-asistente-de-la-app-anade-un-paso-opcional-de-azure-devops-y-jira`](../decisions/2026-11-25-el-asistente-de-la-app-anade-un-paso-opcional-de-azure-devops-y-jira.md)
- Riesgo: el canal oficial de herdr-app y hc puede no ser un instalador de una línea; P1 lo confirma y, si no hay sha256 publicado, `setup` no los instala y guía (D3).
- Riesgo: el canal HTTP de `bond-app pr` abre una vía nueva del contenedor al orquestador; el token es por run, viaja por stdin (D7 de bond-app), solo vale para ese run y esa operación, y el orquestador sigue escuchando solo en loopback (D13). En Linux sin Docker Desktop el contenedor llega al anfitrión por la pasarela de su red (`host.docker.internal` con `--add-host host-gateway`).
- Riesgo: un servicio de usuario y un `bond-app start` a mano compiten por el puerto; `start` y `setup` lo detectan y lo dicen.
- Seguridad: nada se descarga sin verificar su sha256; `setup` nunca pasa credenciales por argumentos ni las escribe fuera de `~/.bond-app`; `uninstall` solo borra datos con `--purge`.
- Pruebas: en contenedores limpios (Debian, Arch) con un HOME desechable y Docker del contenedor o simulado; nunca contra el herdr-app, el hc core ni las máquinas del usuario. Windows: pruebas unitarias en el CI de GitHub; la de extremo a extremo necesita una máquina Windows.

## Fases

### P1: `bond-app doctor` y el canal `bond-app pr` por HTTP

- Resultado: `bond-app doctor` (y `--json`) informa, sin tocar nada, de Node, Docker (servicio, permisos, espacio), herdr-app y hc (versión frente al mínimo), bond, `gh`, mods instalados y al día, datos y token, orquestador (vivo, puerto) e imagen (presente y receta al día), con el arreglo exacto de cada fallo por plataforma; el canal `bond-app pr` funciona por HTTP con token por run.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: ninguna.
- Contratos afectados: comando `bond-app doctor [--json]` (`src/cli.ts`); módulo de comprobaciones reutilizable por `setup` y por la API; canal de `bond-app pr` dentro del contenedor (sustituye el socket de `orchestrator.ts:3388`); README.
- Criterios de aceptación: cada comprobación tiene estado y arreglo; `--json` estable; el código de salida dice si hay algo imprescindible roto; cómo se instalan herdr-app y hc de forma oficial queda confirmado y documentado (URL, formato, sha256); `bond-app pr` sigue funcionando en un run real sin socket Unix y su token no aparece en argv, env ni imagen; regresión de las pruebas actuales de `bond-app pr`.
- Acciones:
  - [x] Comprobaciones, comando y pruebas unitarias (plataformas simuladas).
  - [x] Canal HTTP de `bond-app pr` con pruebas (unitarias e integración con hc en sesión propia).
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:integration` en bond-app; `node bin/bond-app.js doctor` en esta máquina.

### P2: `bond-app setup`

- Resultado: `setup` recorre los pasos con ✓/✗: requisitos (para si falta Node o Docker, D2), instala o actualiza herdr-app y hc verificando el sha256 (D3), instala bond CLI y bond-app por npm con el registro público, instala layout, mods y temas (y pregunta por el lanzador), prepara `~/.bond-app` y el token, comprueba la imagen sin construirla (D5), abre herdr-app con el layout bond y escribe `~/.bond-app/setup.json`. El primer `bond-app` sin argumentos y sin `setup.json` lo propone. Se puede repetir.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P1.
- Contratos afectados: comando `bond-app setup [--yes] [--no-launcher]`; `~/.bond-app/setup.json` (versiones instaladas); entrada `npx -y @jmanuelcorral/bond-app@latest setup`.
- Criterios de aceptación: en un contenedor limpio con Node y Docker, `setup` deja `doctor` en verde salvo la imagen; repetirlo no cambia nada; una descarga con sha256 distinto aborta ese paso; sin Node 22.15 o sin Docker, para con el comando exacto; no usa sudo; no toca la ventana abierta de herdr-app más allá de cambiar al layout.
- Acciones:
  - [x] Pasos, aviso de primer arranque y pruebas (HOME desechable).
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test`; `setup` en contenedores limpios de Debian y Arch.

### P3: el orquestador como servicio de usuario

- Resultado: `setup` instala el orquestador como servicio de usuario (systemd `--user` en Linux, launchd en macOS) y `bond-app service status|start|stop|restart|uninstall` lo gestiona; `start` a mano avisa si el servicio ya ocupa el puerto (D4).
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P2.
- Contratos afectados: comando `bond-app service`; unidades `~/.config/systemd/user/bond-app.service` y `~/Library/LaunchAgents/…plist`; log del servicio en `~/.bond-app`.
- Criterios de aceptación: el servicio arranca al iniciar sesión, se reinicia si cae y usa el mismo directorio de datos y token; `uninstall` lo quita; `doctor` lo refleja; sin servicio, todo sigue como hoy.
- Acciones:
  - [x] Servicio por plataforma con pruebas (ficheros generados) y prueba real en esta máquina con un directorio de datos propio.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test`; `bond-app service status` tras instalarlo en un HOME de prueba.

### P4: `update`, `uninstall`, asistente y documentación

- Resultado: `bond-app update` actualiza bond-app y bond, reinstala los mods, reinicia el servicio y avisa si la imagen queda desactualizada; `bond-app uninstall` quita servicio, mods y lanzador (datos solo con `--purge`); el asistente añade el paso opcional de Azure DevOps y Jira y Ajustes → Avanzado enseña el estado de `doctor` (D8); README con la instalación de una línea.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P2 y P3.
- Contratos afectados: comandos `update` y `uninstall`; `GET /api/v1/doctor` (el mismo informe de P1, sin secretos); mods `bond-settings`/`bond-board` (paso nuevo del asistente); README.
- Criterios de aceptación: `update` deja `doctor` igual o mejor; `uninstall` sin `--purge` conserva `~/.bond-app`; el paso de Azure/Jira se puede saltar y guarda igual que Ajustes; pruebas de UI del paso y del panel de estado.
- Acciones:
  - [x] Comandos, API, UI y documentación con pruebas.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:ui`.

### P5: Windows

- Resultado: bond-app se instala y funciona en Windows x86_64 con Docker Desktop (WSL2): carpeta de herdr-app de Windows, permisos del token y la base de datos con ACL del usuario, acceso directo en el menú Inicio en vez del `.desktop`, tarea programada al iniciar sesión como servicio, y `doctor`/`setup` con sus arreglos para Windows (D7).
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P1 (canal HTTP de `bond-app pr`), P2, P3 y P4.
- Contratos afectados: rutas por plataforma (`src/cli.ts`, `scripts/app-install.ts`), permisos (`src/config.ts`, `src/db/database.ts`), servicio y lanzador; CI con `windows-latest` para typecheck y pruebas unitarias.
- Criterios de aceptación: el CI de Windows pasa; la ruta de herdr-app en Windows queda confirmada; hc conecta con el contenedor de un run (`docker exec … sh -c`) desde Windows; la prueba de extremo a extremo (setup, asistente, un run con `BOND_APP_AGENT_COMMAND` sin agente de pago y su entrega) en una máquina Windows queda registrada, o pendiente de esa máquina si no la hay.
- Acciones:
  - [x] Adaptaciones de plataforma y CI con pruebas.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: CI de GitHub en Windows; prueba manual en una máquina Windows.

### P6: versión de bond-app

- Resultado: release con P1-P5 (CHANGELOG, tag, workflow, staging de npm); tag y push solo con aprobación expresa.
- Dependencias: P1-P5 aceptadas (P5 puede salir con su validación en Windows pendiente si así se acuerda).

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | agy (kevin), `98b0885` + `42fd6f9` (canal por FIFO, D6b), merge `8185ed1`; `npm test` 472/472; integración `pr-fifo` en verde; HTTP descartado tras probarlo con `ufw` |
| P2 | implemented | passed | pending | agy (stuart), `cc3a614`, merge `2bd4a73`; `npm test` 478/478; `setup --dry-run` sin tocar nada; instalación real de herdr-app 0.1.18 y hc 0.1.22 con sha256 en un HOME temporal, idempotente |
| P3 | implemented | passed | pending | agy (bob), `ae5be12`, merge `400ee21` + `3b6fb27` (el servicio usa la instalación global, no la caché de npx); prueba real aislada sin restos |
| P4 | implemented | passed | pending | agy (jerry), `432a3a3`, merge en `main`; `npm test` 501/501, `test:ui` 111/111; `update`/`uninstall --dry-run` correctos |
| P5 | implemented | passed | pending | agy (dave), `76e8362`, merge `5140664` (tarea programada enchufada a `bond-app service`); CI `windows-latest` añadido; ruta de herdr-app en Windows sin confirmar (`%APPDATA%\herdr-app`, `HERDR_APP_HOME`); prueba en una máquina Windows pendiente |
| P6 | implemented | passed | pending | bond-app 0.2.0 (`42f85ff`, tag `v0.2.0`) y 0.2.1 (`71e33b6`, tag `v0.2.1`) con bond 1.16.9 (`9fac088`); npm aprobado por el usuario; `npx -y @jmanuelcorral/bond-app@latest setup` desde npm en contenedores limpios de Debian (con bond 1.16.8 previo) y Arch: bond 1.16.9 y bond-app 0.2.1 globales, `doctor` y `update --dry-run` correctos, segunda ejecución sin cambios |

## Siguiente paso

Revisión del usuario de P1-P6. Pendiente aparte: validar P5 en una máquina Windows real (ruta de herdr-app, hc contra el contenedor de un run y un run de punta a punta). Corrección pendiente de publicar: `doctor` daba `mod:bond-titlebar` como desactualizado tras instalar (comparaba el `version.js` generado con el de ejemplo).

## Evidencia y seguimiento

- P1 (2026-11-25): `bond-app doctor [--json]` (`src/core/doctor.ts`); canal de `bond-app pr` por `docker exec` y FIFO (`/var/run/bond-app/pr.fifo`), con token por run por stdin. El HTTP de D6 se probó en la máquina del usuario: con `ufw` activo, el contenedor no llega al anfitrión ni por la pasarela de su red ni por `host.docker.internal`; de ahí D6b. Canales oficiales confirmados y documentados en el README: herdr-app en `~/.local/share/herdr-app/` con enlace en `~/.local/bin`, `herdr-core` con enlace `hc`, manifiestos con sha256 en `releases.herdr.dev`.
- P2 (2026-11-25): `bond-app setup` (`src/core/setup-install.ts`), aviso en el primer arranque, entrada por `npx`. Descarga real de herdr-app y hc verificada en un HOME temporal.
- P3 (2026-11-25): `bond-app service` (`src/core/service.ts`): systemd `--user`, launchd y, tras P5, tarea programada de Windows.
- P4 (2026-11-25): `bond-app update`, `bond-app uninstall [--purge]` (solo quita lo que instaló, por marca y sha256), `GET /api/v1/doctor`, paso opcional de Azure DevOps y Jira en el asistente y «Estado de la instalación» en Ajustes → Avanzado.
- P5 (2026-11-25): `src/core/paths.ts`, `src/core/permissions.ts` (ACL con `icacls`), `src/core/service-windows.ts`, acceso directo `.lnk`, `.zip`/`.exe` en `setup`, CI con `windows-latest`.
- P6 (2026-11-26): la prueba con lo publicado (0.2.0) en Debian y Arch encontró que el setup dejaba bond-app 0.1.6: bond 1.16.8 traía su propio bin `bond-app` con la dependencia `^0.1.1`, y el setup, bajo `npx`, se daba por instalado. Arreglado en bond 1.16.9 (sin bin ni dependencia; decisión `2026-11-26-bond-deja-de-incluir-bond-app-paquete-aparte-que-instala-y-actualiza-su-instalador` en bond) y bond-app 0.2.1 (comprueba `npm ls -g`, exige bond 1.16.9 y lo instala primero; `update` igual; `doctor` nombra las librerías que le faltan a herdr-app: Debian `libxcb1 libxkbcommon0`, Arch `libxcb libxkbcommon`). Repetida la prueba desde npm: correcta.
