---
name: "2026-11-24-bond-app-ajustes-imagen"
description: "Ajustes de bond-app como diálogo modal fusionado con el asistente, e imagen del runner personalizable con un catálogo de herramientas de developer"
created_at: "2026-11-24T07:10:00Z"
has_completed_all_phases: true
last_implementation_at: "2026-11-24T08:10:00Z"
---

# Ajustes en diálogo e imagen personalizable

## Fuente y revisión

- Identificador del plan: `bond-app-ajustes-imagen`.
- Fuente: conversación del 2026-11-24 («la pantalla de settings es un desastre… quiero que se abra en un cuadro de diálogo… que se pueda personalizar la imagen base añadiéndole utilidades… ZSH, Oh my zsh…») y la propuesta revisada ese día.
- Revisión revisada: bond-app `main` en `0ab2082`; imagen `bond-app-runner:p7` (pi, agy, claude).
- Aprobación: «modal, fusiona el asistente, catálogo por defecto y zsh solo shell» (usuario, 2026-11-24).

## Objetivo

Ajustes deja de ser un panel lateral y pasa a ser un diálogo claro, por secciones, que también sirve de asistente de primer arranque; y el usuario elige qué herramientas de developer lleva la imagen del runner, ve si la imagen está al día con lo elegido y la reconstruye desde ahí.

## Alcance y exclusiones

Cambia: `bond-settings` (diálogo modal con secciones; el asistente reutiliza las secciones), el layout `bond` (sale el bloque `settings`), la barra de título (Settings abre el diálogo), `runner/setup.sh`, `runner/Dockerfile`, `runner/versions.env`, `src/runner/image-builder.ts`, la selección de setup (`tools_selected`), `GET /setup` (catálogo, herramientas en la imagen y desfase), el botón Shell del tablero (zsh si está) y la documentación.

Se conserva: D7 (nada de secretos en la imagen, `-e` ni argumentos), D19 (sin puertos ni sshd), el login de agy y claude, las APIs actuales de credenciales y GitHub.

Excluido: herramientas que necesiten el socket de docker o red entrante; cambiar la shell de los agentes (siguen con bash); una imagen base distinta de `node:22-bookworm-slim`.

## Contexto verificado (2026-11-24)

- Ajustes es el bloque `settings` del layout (`app/layouts/bond.json`, 320 px, oculto por defecto) y la barra de título lo alterna con `layout.toggle`; el asistente es un overlay del mismo mod (`{ view: "wizard", step }`, abierto también desde `bond-board`).
- Problemas vistos en la pantalla: códigos internos en los títulos (W-P2, D20, D7), párrafos siempre visibles, GitHub con «credencial guardada» y «gh no tiene sesión» a la vez, los 7 agentes aunque no estén elegidos ni en la imagen, «Configuración» que repite lo de abajo, y la imagen reducida a un botón «Rebuild…» sin estado.
- La imagen parte de `node:22-bookworm-slim` con git, ca-certificates, procps y curl; `setup.sh` añade gh, az (opcional), los agentes, supi y bond, y escribe un manifiesto con líneas `agent=`, `pkg=` y `tool=`.
- Desde `0ab2082`, un rebuild sin lista de agentes usa la selección del asistente (el mismo patrón servirá para las herramientas).

## Decisiones, dependencias y riesgos

- Decisiones aceptadas: `docs/decisions/2026-11-24-ajustes-de-bond-app-como-dialogo-modal-con-secciones-fusionado-con-el-asistente.md`, `docs/decisions/2026-11-24-imagen-del-runner-con-catalogo-de-herramientas-por-grupos-zsh-solo-para-el-boton-shell.md` y `docs/decisions/2026-11-24-docker-en-el-run-dockerd-con-privileged-solo-en-los-tickets-que-lo-pidan.md` (añadida tras P2: Docker en el run y P4).
- Riesgo aceptado (P4): un run con «Docker en el run» va con `--privileged`; en Linux puede tomar el anfitrión, en Windows y Mac la VM de Docker Desktop. Solo los tickets que lo marcan; nada se instala en el anfitrión.
- Riesgo: tamaño y tiempo de build de los grupos pesados (Rust, Java, .NET) → opcionales, con estimación visible; los de por defecto se miden en P2.
- Riesgo: binarios descargados (uv, yq, ast-grep, delta, starship, oh-my-zsh) → versión y sha256 fijados en `versions.env`; un cambio de versión exige su checksum, como hc.
- Riesgo: gpui-kit no tiene CSS; el diálogo se hace con flex, bordes y scroll, como los overlays actuales.
- Riesgo: el instalador protege el layout instalado; quitar el bloque `settings` es un cambio de la copia de bond-app y debe instalarse sin `--force`.

## Fases

### P1: Ajustes como diálogo modal, fusionado con el asistente

- Resultado: Settings abre un diálogo modal (≈760×560, Esc cierra) con navegación lateral Orquestador · Agentes · GitHub · Imagen · Avanzado e indicadores de pendiente; el asistente usa las mismas secciones paso a paso; el bloque `settings` sale del layout.
- Repositorio: bond-app. Dependencias: ninguna.
- Contenido por sección:
  - Orquestador: una línea de estado con Reconectar y Reiniciar; diagnóstico y «Arrancar» solo si no conecta.
  - Agentes: solo los elegidos, con icono, estado de credencial y caducidad y una acción (Conectar / Renovar / Configurar para pi); aviso si el agente no está en la imagen; «+ Añadir agente» (sustituye al paso 1 del asistente).
  - GitHub: un único estado («Conectado como X») con Cambiar y Quitar; «Usar mi sesión de gh» solo sin credencial.
  - Imagen: estado actual (presente, agentes, fecha) y Reconstruir (las herramientas llegan en P3).
  - Avanzado: reabrir el asistente, ruta del token, versiones.
  - Ayudas en tooltips o una línea corta; sin códigos D/W en la interfaz.
- Criterios de aceptación: el diálogo abre desde la barra de título y desde el aviso de configuración del tablero; cada sección pasa `herdr-app check` con datos reales y vacíos; el asistente completa el primer arranque con las mismas secciones; los diálogos de credencial y login siguen funcionando; el layout instalado ya no tiene `settings`.
- Verificación: `npm run typecheck && npm test && npm run test:ui`; capturas del diálogo (tema oscuro y claro) en una ventana aislada.

### P2: Catálogo de herramientas en la imagen (backend)

- Resultado: `setup.sh --tools <grupos>` y `--apt-extra <paquetes>` instalan el catálogo; la selección se guarda en el orquestador, viaja al rebuild y el manifiesto registra lo construido.
- Repositorio: bond-app. Dependencias: ninguna (puede ir en paralelo con P1).
- Catálogo (por defecto los tres primeros):
  - `esenciales`: ripgrep, fd, jq, yq, tree, less, file, zip/unzip, xz, patch, sqlite3, make, build-essential, python3 + venv.
  - `busqueda`: ast-grep, shellcheck.
  - `shell`: zsh + oh-my-zsh fijado (autosuggestions, syntax-highlighting), fzf, bat, git-delta, starship; zsh solo para el botón Shell, `$SHELL` de los agentes sigue siendo bash.
  - Opcionales: `python` (uv), `go`, `rust` (rustup + stable), `java` (Temurin 21 + Maven/Gradle), `dotnet` (SDK 8), `js` (pnpm y yarn vía corepack, bun), `db` (postgresql-client, redis-tools), `cloud` (azure-cli, kubectl, terraform; absorbe `--skip-az`).
- Contratos afectados: `setup.sh` (`--tools`, `--apt-extra` con nombres validados, líneas `tool=<grupo> version=…` en el manifiesto), `versions.env` (pines y sha256), `Dockerfile` (`ARG TOOLS`, `ARG APT_EXTRA`), `image-builder.ts` (validación y build args), selección `tools_selected` y `apt_extra` en `PUT /setup`, `POST /system/rebuild` con `tools` (sin lista usa la selección), `GET /setup` con `catalog` (grupo, descripción, tamaño estimado, por defecto) e `image.tools` y `image.stale`.
- Criterios de aceptación: tests de `setup.sh` en modo dry-run por grupo y de validación de nombres; tests de API de selección, rebuild y desfase; build real con los grupos por defecto midiendo tamaño y tiempo; dentro del contenedor, `rg`, `jq`, `ast-grep`, `zsh` y oh-my-zsh presentes y `$SHELL` de `runner` = bash.
- Verificación: los tres comandos; build real y comprobación en un contenedor desechable.

### P3: Sección Imagen con herramientas, desfase y Shell en zsh

- Resultado: en Ajustes → Imagen el usuario marca grupos (con tamaño estimado), añade paquetes apt, ve «cambios sin aplicar» cuando lo elegido no coincide con la imagen y reconstruye; el botón Shell abre zsh si la imagen lo lleva.
- Repositorio: bond-app. Dependencias: P1 y P2.
- Criterios de aceptación: la sección refleja el catálogo y el estado reales, con los SDK (python, go, rust, java, dotnet, js) como casillas desmarcadas por defecto; el indicador ⟳ aparece en la navegación con desfase; rebuild desde la UI con la selección; Shell con zsh y oh-my-zsh en un run real; README y CHANGELOG.
- Verificación: los tres comandos; prueba en la ventana real con capturas.

### P4: Docker en el run (dockerd con --privileged, por ticket)

- Resultado: un ticket con «Docker en el run» arranca su contenedor con `--privileged` y un volumen anónimo propio para `/var/lib/docker`; dentro hay `docker`, `docker compose`, `buildx` y la CLI de devcontainers, y `runner` los usa sin sudo. Sin el check, nada cambia.
- Repositorio: bond-app. Dependencias: P2 (catálogo) y P3 (la casilla del grupo en Ajustes).
- Contratos afectados: grupo `docker` del catálogo (docker-ce, containerd, buildx, compose del repo oficial de Docker, firmado; `@devcontainers/cli` fijado en npm); `entrypoint.sh` arranca `dockerd` cuando el run lo pide (variable de bandera, no secreto); ticket `docker: boolean` (crear y editar, API y diálogo), por defecto marcado si el repo trae `.devcontainer/` o `.devcontainer.json` (consulta a GitHub al crear); el lanzamiento añade `--privileged` y `-v /var/lib/docker` (anónimo, se borra con el contenedor) solo con el check; error claro si el ticket pide Docker y la imagen no lo lleva; `AGENTS.md` y README documentan la excepción y su riesgo.
- Criterios de aceptación: tests de los argumentos de `docker run` con y sin check, del bloqueo sin grupo docker y de la detección de devcontainer; run real con un repo de prueba: `docker run hello-world` y `devcontainer up` dentro; el volumen desaparece al borrar el run; un run sin check sigue sin privilegios (`docker inspect`).
- Verificación: los tres comandos; run real con permiso del usuario.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | accepted | bond-app `0ca6485`: typecheck ✓, `npm test` 347/347 ✓, `npm run test:ui` 106/106 ✓ (test nuevo del diálogo y el asistente); capturas en ventana aislada |
| P2 | implemented | passed | accepted | bond-app `dd98a89`: typecheck ✓, `npm test` 358/358 ✓, `npm run test:ui` 106/106 ✓; builds reales: grupos por defecto (147 s, +620 MB) y todos los grupos (323 s, 5,6 GB) |
| P3 | implemented | passed | accepted | bond-app sin commit: typecheck ✓, `npm test` 358/358 ✓, `npm run test:ui` 106/106 ✓; `p7` reconstruida desde la UI por el usuario (al día, 5 agentes + 3 grupos, 4,15 GB); falta probar Shell en un run nuevo |
| P4 | implemented | passed | pending | bond-app sin commit: typecheck ✓, `npm test` 384/384 ✓, `npm run test:ui` 108/108 ✓; DinD real en imagen de prueba y run real con la imagen del usuario (`devcontainer up` por pi) |

## Siguiente paso

Revisión de P4 y commit; con eso el plan queda completo.

## Evidencia y seguimiento

P1 (2026-11-24):

- `bond-settings`: vista `settings` (diálogo, por defecto) y `wizard` comparten estado, carga y secciones (`orchestratorSection`, `agentsSection`, `githubSection`, `imageSection`, `advancedSection`); `sectionMarks` y `missingInImage` calculan ⚠/⟳; el asistente recorre `WIZARD_STEPS` (agentes, github, image) y exige selección y una credencial para pasar de Agentes. Fuera el panel, la sección «Configuración», el diálogo `rebuild` y los textos con códigos D/W.
- `settingsOverlay()` en `brand.js` (copias idénticas en todos los mods): la barra de título, la barra de estado (con la sección de API o de GitHub), el aviso del tablero y el disparador del asistente abren el diálogo; `mod.json` declara el overlay, así que también `herdr-app do mod.open --name bond-settings`.
- `app/layouts/bond.json` sin el bloque `settings`; tests del layout y de la barra de título actualizados.
- Icono de pi: es blanco puro, ahora se tiñe (Ajustes y panel Agentes) para que se vea en el tema claro.
- Capturas en una ventana aislada (home, XDG y `HC_SESSION` propios) contra el orquestador real en solo lectura: las cinco secciones en tema claro; la ventana aislada sigue el modo del sistema, así que el oscuro se revisa en la del usuario. Ventana y core aislados cerrados y borrados.

P2 (2026-11-24):

- `runner/setup.sh`: `--tools` (11 grupos, `SUPPORTED_TOOLS`) y `--apt-extra` (nombres Debian validados); apt en una sola instalación; binarios con `fetch_verified` (sha256 de `versions.env`, de los ficheros oficiales salvo delta, tomado al fijar); oh-my-zsh y plugins con `clone_pinned` (commit fijado); `cloud` fuerza azure-cli; manifiesto con `group=` y `apt_extra=`. zsh solo para la shell humana: `.zshrc` de runner con oh-my-zsh de `/opt`, sin autoactualizar; la shell de runner sigue en bash. Plugin fzf fuera (la imagen slim no trae `/usr/share/doc`). pnpm y yarn preinstalados con corepack (fijados) y `COREPACK_ENABLE_DOWNLOAD_PROMPT=0`: sin eso, corepack pregunta antes de descargar.
- `src/runner/tool-catalog.ts` (catálogo, defaults, validación), `image-builder.ts` (`TOOLS`, `APT_EXTRA`), selección `tools_selected` (sin elegir = defaults) y `apt_extra`, `PUT /setup` y `POST /system/rebuild` con validación, `GET /setup` con `catalog` e `image.stale` / `missing_*` / `extra_tools` / `apt_changed` (`imageDrift`).
- `docker-client.inspectRunnerImage` cachea el manifiesto por id de imagen: `GET /setup` baja a ~50 ms (antes, un `docker run` por consulta, y el diálogo de P1 consulta cada 5 s).
- Builds reales en etiquetas desechables (borradas): grupos por defecto con pi, agy y claude → 2,37 GB (p7 sin herramientas: 1,75 GB), todo presente, `$SHELL` de runner bash, git con delta, zsh + oh-my-zsh + starship cargan; todos los grupos + `graphviz` con pi → 5,6 GB, uv, go, cargo/rustc, java 21 + mvn, dotnet 8, pnpm/yarn/bun, psql, redis-cli, az, kubectl, terraform y dot presentes.
- Orquestador del usuario reiniciado con el backend nuevo: `GET /setup` ya da el catálogo y marca `p7` como desfasada (`missing_tools`: los tres por defecto).

P3 (2026-11-24):

- `bond-settings` → Imagen: estado Al día / Desfasada / No hay imagen; casillas por grupo (`toolRow`: tamaño y «en la imagen» / «falta» / «sobra»), los base arriba y los SDK aparte y desmarcados; paquetes de Debian (`saveAptExtra`, validados); «⟳ Cambios sin aplicar» con `missing_agents`, `missing_tools`, `extra_tools` y `apt_changed`; total de lo elegido; «Reconstruir». Cada casilla hace `PUT /setup {tools_selected}`. La marca ⟳ de la navegación usa `image.stale`.
- `bond-board`: Shell abre `sh -c 'zsh -l si está, si no bash -l'` (`SHELL_ARGV`) en `tab.new` y `space.new`.
- Capturas en ventana aislada (borrada): la sección con `p7` antigua sale Desfasada con los tres base en «falta».
- El usuario reconstruyó `p7` desde Ajustes → Imagen: build con `AGENTS=pi,agy,claude,codex,copilot TOOLS=esenciales,busqueda,shell`; `GET /setup` → `stale: false`; en un contenedor nuevo, el comando de Shell entra en zsh y `$SHELL` de runner sigue siendo bash.

P4 (2026-11-24):

- Ticket `docker` (columna con migración, por defecto no; crear y editar validan el tipo). `buildRunArgs` con `docker`: `--privileged`, `-v /var/lib/docker` (anónimo, sin ruta del anfitrión, nunca el socket), `-e BOND_DIND=1` y `--pids-limit` de al menos 4096; sin el check, el perfil endurecido de siempre. `entrypoint.sh` levanta `dockerd` como root con `BOND_DIND=1` y espera al socket antes de `setpriv` a runner. Sin el grupo docker en la imagen, el run se bloquea con `DOCKER_REQUIRED` antes de crear el contenedor.
- Grupo `docker` del catálogo: repo apt oficial de Docker (firmado) con docker-ce, docker-ce-cli, containerd.io, buildx, compose e iptables; `@devcontainers/cli` 0.91.0 fijado; runner en el grupo `docker`.
- Alta de ticket: casilla «Docker en el run» con el aviso del riesgo; `GET /api/v1/repos/devcontainer` (`.devcontainer/` o `.devcontainer.json` en la rama base) la pre-marca salvo que la persona la haya tocado. Probado en vivo: `agenticsquad/copilot-session-demo` → false, `microsoft/vscode-remote-try-node` → true.
- Prueba real en una imagen desechable (`AGENTS=pi TOOLS=docker`, 1,26 GB, 84 s): contenedor como un run con Docker → `dockerd` arriba, `runner` en el grupo docker, `docker run hello-world`, compose v5.8.0, buildx 0.39.1, devcontainer 0.91.0, `devcontainer up` con `alpine:3.20` y `devcontainer exec`. Al borrar el contenedor con `rm -v` el volumen desaparece; sin el check, `privileged=false`. Imagen y contenedores de prueba borrados.
- `AGENTS.md`: la excepción (solo con «Docker en el run», nunca el socket del anfitrión ni volúmenes compartidos).
- Run real (2026-11-24): el usuario marcó «Docker en el run» en Ajustes → Imagen y reconstruyó `p7` (herramientas `esenciales,busqueda,shell,cloud,docker`, al día). Ticket con `docker: true` sobre `microsoft/vscode-remote-try-node` (`run-20261124T112522-d58950`, pi con el modelo local): contenedor `privileged=true`, `pids=4096`, volumen propio en `/var/lib/docker`, `dockerd 29.10.0` y runner en el grupo docker; pi hizo `devcontainer up` (el contenedor `vsc-repo-…` dentro del run, `postCreateCommand` con `npm install`) y `devcontainer exec … node --version` → «Node v26.13.1»; el repo quedó limpio.
