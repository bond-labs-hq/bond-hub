---
name: "2026-11-19-bond-app-runner-image-agentes"
description: "Script runner/setup.sh que construye una imagen del runner con los agentes elegidos, su config (p.ej. modelos LAN de pi) y opcionalmente credenciales, lista para ejecutar sin pasos previos"
created_at: "2026-11-19T09:10:54Z"
has_completed_all_phases: false
---

# Imagen del runner con agentes, config y credenciales vía script

## Source and revision

- Plan identifier: `2026-11-19-bond-app-runner-image-agentes`.
- Source: petición del usuario (2026-11-19): script de instalación en la imagen al que se le pasa qué agentes instalar y sus credenciales/config; construir la imagen y que luego sea solo «ejecutar». Soporte para pi, claude, codex, agy y copilot; más `gh` y la CLI de Azure DevOps. Montar también la config de agentes (p. ej. los modelos LAN de pi). Opción «A» elegida: credenciales por stdin como hoy, de momento.
  Reviewed revision: bond-app `main` @ `1217afc` (P1 añadido sobre `40bc3bf`; alcance bond-en-imagen añadido el 2026-11-19 sobre `0cc399c`).
- Reference repository and branch: `bond-app`, base `main`.
- Design baseline: `runner/Dockerfile` (pins y «no credentials baked in», D8/D7), `src/runner/image-builder.ts` (builder clásico, sin buildx — spike `spike/RESULTADO.md`), `src/core/orchestrator.ts` (inyección de credenciales/config por agente; `models.json` de pi → `/home/runner/.pi/agent/models.json`), reglas de `AGENTS.md` (sin volúmenes compartidos entre contenedores; secretos fuera de env/args).
- Approval: plan y opción A aprobados explícitamente por el usuario en la conversación del 2026-11-19 («A de momento…», «sí» a guardar). Ampliación bond-en-imagen aprobada por el usuario el 2026-11-19: «dentro de la imagen siempre es en modo TUI por defecto, generamos desde el app la instalacion de bond con los valores de lo que ya tenemos configurado. Haz un plan y vamos con ello».
- Plan relacionado: `2026-11-19-bond-app-wizard-configuracion.md` (el paso 4 del wizard dispara el rebuild con la selección; P2-P5 de este plan le dan el contenido real).

## Goal

`runner/setup.sh` instala en la imagen los agentes pedidos (`pi, claude, codex, agy, copilot`) con versiones fijadas, `gh` y la CLI de Azure DevOps, y monta en el home del usuario `runner` la config por agente que se le pase (URLs base LAN, ids de modelo) y, opcionalmente, credenciales desde un fichero 0600. Con eso `bond-app` reconstruye la imagen (`/system/rebuild` con parámetros) y un contenedor de esa imagen funciona «ejecutar y listo».

Ampliación (2026-11-19): la imagen lleva **bond** instalado con versión fijada y **personalizado con los valores ya configurados en la app** (proveedores de pi, modelo de sugerencias, agents elegidos): el run de un ticket de pi arranca **`bond tui` en modo TUI por defecto** (logos, statusbar, skills, supi), no un `pi` pelado, de modo que el pi del runner se vea y comporte como el pi de casa.

## Scope and exclusions

- Cambia: `runner/` (nuevo `setup.sh`, Dockerfile con `ARG AGENTS`/`CONFIG_DIR`), `src/runner/image-builder.ts`, endpoint `/system/rebuild`, manifiesto de imagen, tests y README del runner.
- Se mantiene: la inyección de credenciales/config por stdin en cada run (D7/D8) — sigue teniendo prioridad sobre lo horneado; aislamiento del usuario `runner` (uid 10001); sin volúmenes compartidos.
- Excluido: wizard/UI de selección de agentes (plan de configuración aparte), Jira, Azure DevOps en runs (clone/PR), modelos LAN para agentes que no lo soporten, volúmenes de trabajo por ticket (opción «C», aplazada).

## Verified context

- `runner/Dockerfile` instala solo bond, pi, hc/herdr; claude/codex/agy/copilot no están en la imagen hoy (`src/core/hub.ts:205` avisa «el agente no está en la imagen»).
- El builder usa el builder clásico (`DOCKER_BUILDKIT=0`, sin buildx en esta máquina): no se puede depender de `RUN --mount=type=secret`.
- `src/runner/image-builder.ts` fija versiones vía ARG (`RunnerVersions`) con sanitizer de errores (M4).
- El orquestador ya escribe la config del agente en rutas conocidas del contenedor (`models.json` de pi en `/home/runner/.pi/agent/models.json`); la config LAN de pi del host vive en `~/.pi/agent/models.json`.
- Reglas AGENTS.md: sin credenciales en env/args/imagen (D8; la horneada es excepción acotada por decisión), sin volúmenes compartidos entre contenedores.
- Hipótesis a verificar en P1 (no confirmado): paquetes exactos y mecanismos de login/config de `agy` y `copilot` CLI; paquete de `azure-cli`/extensión `azure-devops` en bookworm-slim.

## Decisions, dependencies, and risks

- D-A: la imagen construida con credenciales es un secreto local: nunca se sube a un registry; el README lo deja explícito (usuario, 2026-11-19).
- D-B: soporte del script: pi, claude, codex, agy, copilot + `gh` + `az devops`; `opencode` y `crush` fuera por ahora (usuario, 2026-11-19).
- D-C: los paquetes exactos y rutas de config de `agy` y `copilot` se verifican en P1; si alguno no admite config offline, se documenta y ese agente sigue con la inyección por stdin (usuario, 2026-11-19).
- D-E: la config de agentes (URLs/modelos, sin secretos) se hornea vía `setup.sh --config`; los tokens, si se hornean (`--credentials`, opcional), quedan cubiertos por D-A; por defecto (opción A) viajan por stdin (usuario, 2026-11-19).
- D-F: sin volumen de trabajo compartido: el trabajo vive en git (rama/PR); la opción «C» (volumen por ticket) queda aplazada (usuario, 2026-11-19).
- D-G: el runner ejecuta **bond**, no el agente pelado: por defecto el run de un ticket lanza `bond tui --agent <agente>` (modo TUI por defecto dentro de la imagen, usuario 2026-11-19). El lanzador pelado actual queda como fallback configurable (`runner_launcher`). Motivación explícita del usuario: **bond es el harness** (skills, instrucciones, sync de config, decisiones, presupuesto); si no se instala y ejecuta dentro del contenedor, el run pierde todo eso — «si no lo instalamos dentro del contenedor tenemos un problema». No es cosmética: es el contrato de cómo trabaja un agente de bond.
- D-H: bond entra en la imagen desde la release de GitHub `jmanuelcorral/bond` con versión fijada en `versions.env` (no npm: el paquete `bond` de npm es otro proyecto; este no está publicado en npm). Requiere Node ≥ 22.18: se sube el pin de la base si el actual no lo cumple.
- D-I: «instalar bond con los valores de lo ya configurado» = bond-app genera en el `config_dir` del build la config horneable derivada del estado del wizard (pi `models.json` sin claves, `~/.bond/config.toml` con `update.auto=false`, modelo de sugerencias) y `setup.sh` la hornea; claves y tokens NO se hornean (D-A/D-E): siguen por stdin en cada run.
- D-J: el paquete supi (`npm:@mrclrchtr/supi-prompt-suggestions`, versión fijada) se instala en la imagen en este plan: sin él, el `supi/config.json` inyectado es inerte.
- Riesgo: `bond tui` dentro del contenedor necesita arrancar sin preguntas (BOND_NO_UPDATE=1, sin `bond init` interactivo: el workdir del run debe traer `.bond/bond.toml` generado o lanzarse con flags no interactivos). Se resuelve en el spike de P4 antes de tocar el lanzador.
- Riesgo: la integración de estado de runs de bond-app (board wait/running) puede apoyarse en señales del agente pelado (extensión herdr-agent-state); con bond en medio hay que verificar que las señales siguen llegando desde dentro del contenedor (P4/P5).
- Riesgo: credenciales horneadas son extraíbles de la imagen (`docker history`, `docker save`) — mitigado por D-A y por que `--credentials` es opcional.
- Riesgo: builder clásico no admite secret mounts; se asume copiado de fichero en el contexto de build con validación de ruta dentro del contexto.
- Dependencia: nada bloquea P1; P2 depende de P1; P4 de P2; P5 de P4; P3 puede correr en paralelo a P4 (e2e de la base de agentes).

## Phases

### P1: `runner/setup.sh` — instalador de agentes, CLI y config

- Outcome: `bash runner/setup.sh --agents pi,copilot --config runner/config.example` deja en un Debian bookworm-slim los CLIs de los agentes elegidos + `gh` + `az devops`, la config instalada en `/home/runner` y el manifiesto `/opt/runner-agents`; sin `--config`/`--credentials` solo instala.
- Owning repository: bond-app.
- Dependencies: ninguna.
- Affected contracts: nuevo script `runner/setup.sh`; nuevo `runner/versions.env` (pins por agente); `runner/credentials.example.env` y `runner/config.example/` (plantillas sin secretos); manifiesto `/opt/runner-agents`.
- Repos: bond-app.
- Acceptance criteria:
  1. Lista de agentes validada (desconocido → error claro, salida ≠ 0); solo instala los pedidos.
  2. `--config` copia únicamente los ficheros listados por agente (pi `models.json`, codex `config.toml`, claude `settings.json`, copilot/agy según verificación D-C), rechaza JSON/TOML inválidos y agentes sin entrada, permisos 0644/0600.
  3. `--credentials <fichero>` (0600 opcional): `GH_TOKEN` → `gh auth login --with-token`; token claude/codex/agy/copilot → ficheros de credenciales del agente; nunca loguea valores.
  4. `gh` del repo oficial de apt; `azure-cli` + `az extension add --name azure-devops`; `az devops -h` responde.
  5. `/opt/runner-agents` lista agentes instalados, versiones y hash de config.
  6. Idempotente: ejecutarlo dos veces no duplica ni rompe.
- Actions:
  - [x] Verificar paquetes/mecanismos reales de agy y copilot (D-C) y documentarlo en el script.
  - [x] Escribir `setup.sh`, `versions.env`, plantillas `credentials.example.env` y `config.example/` (ejemplo provider LAN de pi).
  - [x] Tests de unit del script (bash: validaciones, plantillas, parseo) y wiring para `npm test`.
  - [x] Presentar evidencia y parar para revisión.
- Verification: `npm run typecheck && npm test`; shellcheck del script; prueba local en contenedor `debian:bookworm-slim`: instalación con y sin `--config`, config inválida rechazada.
- Risks y recovery: si `azure-cli` no instala limpio en slim, alternativa pipx/documentada; recuperación: el script es aditivo, no toca lo existente.

### P2: integración con `Dockerfile` e `image-builder` + endpoint

- Outcome: `POST /api/v1/system/rebuild {agents, config_dir?, credentials_file?}` construye la imagen con `setup.sh` (`ARG AGENTS`, `ARG CONFIG_DIR`), y el estado del sistema expone qué agentes hay en la imagen leyendo `/opt/runner-agents`.
- Owning repository: bond-app.
- Dependencies: P1.
- Affected contracts: `runner/Dockerfile` (ARGs + invocation de setup.sh, manteniendo pins hc/herdr/bond con sha256), `rebuildRunnerImage(image, versions?, opts?)` en `src/runner/image-builder.ts`, `POST /system/rebuild` en `src/server/app.ts`, estado/`image_present` con manifiesto.
- Repos: bond-app.
- Acceptance criteria:
  1. `AGENTS` se pasa como build-arg validado (solo soportados); agente no soportado → 400 sin invocar docker.
  2. `config_dir`/`credentials_file` validados: existentes, dentro de una allowlist de rutas del contexto, credenciales 0600 requeridas; el mensaje de error del build sigue sin traer stderr de docker (M4).
  3. La imagen resultante lleva `setup.sh` y el manifiesto; `GET` de estado reporta agentes instalados + hash de config.
  4. Rebuild con la selección actual reproduce la imagen actual (misma versión pin) sin cambios.
- Actions:
  - [x] Modificar Dockerfile e image-builder con `agents/config_dir/credentials_file` (+ `skip_az/skip_gh`; az fuera por defecto — decisión del usuario 2026-11-19).
  - [x] Endpoint y estado; tests unitarios (args, validaciones 400, parseo del manifiesto).
  - [x] Instalar supi en `setup.sh` con versión fijada en `versions.env` (D-J), solo cuando `pi` esté en `AGENTS`; el manifiesto lo refleja (`pkg=supi`).
  - [x] Presentar evidencia y parar para revisión.
- Verification: `npm run typecheck && npm test && npm run test:ui`; `herdr-app check` de los mods tocados (si la UI muestra el estado).
- Risks y recovery: builds de hasta 15 min; si el builder clásico no digiere algo del Dockerfile nuevo, se simplifica el ARG handling; sin migraciones de datos.

### P4: bond dentro de la imagen — spike e instalación con config de la app

- Outcome: la imagen lleva bond (release fijada, D-H) + Node ≥ 22.18 + supi, horneada con la config derivada del wizard (D-I); `bond --version` responde en el contenedor y `bond tui` arranca en un repo de prueba dentro del contenedor **sin preguntas**.
- Owning repository: bond-app (si el spike revela que falta un flag en bond, se documenta y se reporta a bond; no se parchea bond desde aquí).
- Dependencies: P2.
- Affected contracts: `runner/setup.sh` (`--with-bond`), `runner/versions.env` (`BOND_VERSION`), pin de la base Dockerfile (Node ≥ 22.18), config generada en el `config_dir` del build (D-I); manifiesto `/opt/runner-agents` ampliado con `bond` y `supi`.
- Acceptance criteria:
  1. Spike documentado en `runner/SPIKE-BOND.md`: cómo arranca `bond tui` dentro del contenedor con hc (fuera de Herdr: «arranca su servidor y engancha la interfaz»), qué evita toda interacción (`BOND_NO_UPDATE=1`, `[update] auto=false`, `.bond/bond.toml` pre-generado en el workdir o equivalente) y cómo viaja el encargo del ticket al agente a través de bond.
  2. `setup.sh --with-bond` descarga la release fijada (checksum), instala bond y deja `bond --version` OK; sin red → error claro del build.
  3. Con `--config` de la app: `~/.bond/config.toml` y la personalización de pi horneados en `/home/runner`; el `models.json` horneado **no contiene claves** (validación explícita, D-I).
  4. El manifiesto lista `bond <versión>` y `supi <versión>`.
- Actions:
  - [x] Spike de `bond tui` en contenedor (criterio 1) y decisión de flags → `runner/SPIKE-BOND.md`.
  - [x] `--with-bond` en setup.sh + `BOND_VERSION` en versions.env (1.16.4: primera con `tui`); el Dockerfile ya no instala bond inline.
  - [x] Config de máquina bond horneada por `setup.sh --with-bond`: `bond setup --yes --no-suggestions` como `runner` + `[update] auto=false` (D-I). Nota de alcance: la personalización de pi sigue inyectándose **por run** (el rebuild del wizard no manda `config_dir`), así que la imagen no lleva claves — lado seguro de D-I; un generador `estado del wizard → config_dir` con validación anti-claves queda como mejora futura.
  - [x] Tests de unit (`--with-bond` planificado, manifiesto `pkg=bond`, pin >= 1.16.4 en el Dockerfile test) y evidencia; parar para revisión.
- Verificación real: imagen `bond-app-runner:p6` (AGENTS=agy,pi): `bond 1.16.4`, manifiesto `pkg=bond version=1.16.4` + `pkg=supi`, `~/.bond/config.toml` con `[update] auto=false`, extensión `herdr-agent-state.ts` instalada, sonda `bond tui --help` OK.
- Verification: `npm run typecheck && npm test && npm run test:ui`; build real con `AGENTS=pi` + bond y comprobación dentro del contenedor (`bond --version`, `bond tui` en un repo desecho con `.bond/bond.toml`).
- Risks y recovery: si `bond tui` no arranca 100% sin interacción hoy, se documenta el mínimo cambio necesario en bond y P5 queda bloqueada explícitamente hasta tenerlo (no se improvisa).

### P5: lanzador del run con bond (TUI por defecto) + e2e y docs

- Outcome: por defecto, un run de pi lanza `bond tui --agent pi` en el workdir del ticket (D-G); el lanzador pelado queda detrás del ajuste `runner_launcher = "bond" | "pi"`. El run termina, abre PR y el board sigue viendo wait/running como hoy.
- Owning repository: bond-app.
- Dependencies: P4.
- Affected contracts: `src/core/orchestrator.ts` (comando del run según launcher), ajuste `runner_launcher`, manifiesto (si la imagen no tiene bond, fallback pelado con aviso en el run).
- Repos: bond-app.
- Acceptance criteria:
  1. Run pi con imagen con bond: la consola muestra el TUI de bond (logos/statusbar) con el ticket y el encargo ya en el agente, sin interacción humana para arrancar.
  2. El board sigue clasificando el run (running/waiting/finished) con bond en medio; si las señales no llegan, el run se marca como error claro en vez de colgarse.
  3. Con `runner_launcher="pi"` o imagen sin bond, el comportamiento es el actual (fallback).
  4. README del runner actualizado: flujo completo wizard → rebuild → run con bond.
- Actions:
  - [x] Implementar lanzador por ajuste en el orquestador (`resolveAgentCommand`: `bond tui --agent X -- [‑‑model m] <encargo>`, sonda en contenedor: bond con `tui` + `.bond/bond.toml`; fallback pelado) + ajuste `runner_launcher` + tests unitarios (`launcher-bond.test.ts`, 8 casos).
  - [x] e2e en el demo (imagen real con bond + ticket de verdad) y registro de evidencia: run `run-20261119T155317-fff97b` en `bond-app-sandbox-2` — proceso `bond tui --agent pi -- --model … <encargo>`; la captura del pane muestra la barra de bond (`🤖 gru@w1:p1 📁 repo 🌿 rama 🧠 modelo / 📊 % 💰 🕐 ⚡ 📝 ✅❌`) y el header con skills/prompts/extensions del repo; el board clasifica el run (`agent: bond`, live).
  - [ ] README + presentación de evidencia; parar para revisión.
- Verification: suite completa + `herdr-app check` de los mods tocados + run real en el demo.
- Risks y recovery: si el estado del run no sobrevive a bond en medio, el defecto vuelve a `pi` pelado por defecto y el TUI de bond queda como opción explícita; ninguna migración.

### P3: verificación end-to-end y docs «script → build → ejecutar»

- Outcome: README del runner documenta el flujo completo; una imagen real con `AGENTS=pi,copilot` + config LAN de ejemplo pasa las comprobaciones dentro del contenedor, y bond-app lanza un run pi con esa imagen sin pasos previos.
- Owning repository: bond-app.
- Dependencies: P2 (la parte de runs con bond espera a P5; la de agentes puros no espera a P4/P5).
- Affected contracts: docs (`runner/README.md`), sin cambios de código salvo arreglos que revele la prueba.
- Repos: bond-app.
- Acceptance criteria:
  1. `docker run <imagen>`: `pi --version`, `copilot --version`, `gh --version`, `az --version` OK; `command -v claude` vacío si no se pidió.
  2. Con `--config` de prueba: pi lista el modelo LAN del provider de ejemplo; config rota → el build falla con mensaje claro.
  3. Con `--credentials` de prueba (token falso): `gh auth status` dentro del contenedor no revela el token; sin `--credentials`, no hay ficheros de credenciales.
  4. README: uso del script, plantilla de config, advertencia D-A (imagen con credenciales = secreto local, nunca push).
  5. Un run de bond-app con la imagen nueva termina y abre PR como hoy.
- Actions:
  - [ ] Construcciones de prueba reales (matriz de arriba) y registro de evidencia.
  - [ ] README del runner + enlace desde el README principal.
  - [ ] Comprobar un run real con la imagen nueva.
  - [ ] Presentar evidencia y parar para revisión.
- Verification: comandos `docker run` de los criterios + suite completa (`npm run typecheck`, `npm test`, `npm run test:ui`).
- Risks y recovery: Builds lentos (15 min); se prueba primero con `AGENTS=pi` mínimo. Ninguna migración.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | rama `plan/bond-app-runner-image-agentes-p1`, `40bc3bf` en bond-app `main`; run `docs/decisions/runs/2026-11-19-kevin-use-the-plan-execute-skill-to-implement.md`; verificado en `main`: `npm test` 225/225 (2026-11-19) |
| P2 | implemented | passed (unit 269/269, UI 55/55, shellcheck OK, hadolint OK) | awaiting_review | bond-app main sin commitear |
| P3 | pending | not_run | pending | none yet |
| P4 | implemented | passed (unit 280/280, build real p6 verificado) | awaiting_review | `runner/SPIKE-BOND.md`; imagen p6 con bond 1.16.4 + config de máquina |
| P5 | implemented | passed (unit 280/280 + UI 55/55; e2e con barra de bond visible) | awaiting_review | run `run-20261119T155317-fff97b` (p6): `bond tui --agent pi` con statusbar y señales del board |

## Next step

Aceptar P2+P4+P5 (evidencia: builds reales `p5`/`p6` y run con bond en el demo) y commitear bond-app (incluye fixes W-P5). Después: P3 (e2e agentes puros + README del runner con el flujo wizard → rebuild → run con bond). Nota para P3 (del informe de P1): `gh auth login --with-token` valida online, así que la prueba con credenciales necesitará un stub de `gh` o token real.

## Evidence and tracking

- Decisiones registradas en la memoria de decisiones del hub: `2026-11-19-imagen-runner-agentes-opcion-a` (pendiente de volcar al guardar aprobada), D-A..D-F de este plan.
- Sin issue remoto; el progreso local es esta tabla.
