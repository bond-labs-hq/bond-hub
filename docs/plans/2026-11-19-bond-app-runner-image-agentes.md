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
- Reviewed revision: bond-app `main` @ `1217afc`.
- Reference repository and branch: `bond-app`, base `main`.
- Design baseline: `runner/Dockerfile` (pins y «no credentials baked in», D8/D7), `src/runner/image-builder.ts` (builder clásico, sin buildx — spike `spike/RESULTADO.md`), `src/core/orchestrator.ts` (inyección de credenciales/config por agente; `models.json` de pi → `/home/runner/.pi/agent/models.json`), reglas de `AGENTS.md` (sin volúmenes compartidos entre contenedores; secretos fuera de env/args).
- Approval: plan y opción A aprobados explícitamente por el usuario en la conversación del 2026-11-19 («A de momento…», «sí» a guardar).

## Goal

`runner/setup.sh` instala en la imagen los agentes pedidos (`pi, claude, codex, agy, copilot`) con versiones fijadas, `gh` y la CLI de Azure DevOps, y monta en el home del usuario `runner` la config por agente que se le pase (URLs base LAN, ids de modelo) y, opcionalmente, credenciales desde un fichero 0600. Con eso `bond-app` reconstruye la imagen (`/system/rebuild` con parámetros) y un contenedor de esa imagen funciona «ejecutar y listo».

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
- Riesgo: credenciales horneadas son extraíbles de la imagen (`docker history`, `docker save`) — mitigado por D-A y por que `--credentials` es opcional.
- Riesgo: builder clásico no admite secret mounts; se asume copiado de fichero en el contexto de build con validación de ruta dentro del contexto.
- Dependencia: nada bloquea P1; P2 depende de P1; P3 de P2.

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
  - [ ] Modificar Dockerfile e image-builder con `agents/config_dir/credentials_file`.
  - [ ] Endpoint y estado; tests unitarios (args, validaciones 400, parseo del manifiesto).
  - [ ] Presentar evidencia y parar para revisión.
- Verification: `npm run typecheck && npm test && npm run test:ui`; `herdr-app check` de los mods tocados (si la UI muestra el estado).
- Risks y recovery: builds de hasta 15 min; si el builder clásico no digiere algo del Dockerfile nuevo, se simplifica el ARG handling; sin migraciones de datos.

### P3: verificación end-to-end y docs «script → build → ejecutar»

- Outcome: README del runner documenta el flujo completo; una imagen real con `AGENTS=pi,copilot` + config LAN de ejemplo pasa las comprobaciones dentro del contenedor, y bond-app lanza un run pi con esa imagen sin pasos previos.
- Owning repository: bond-app.
- Dependencies: P2.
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
| P2 | pending | not_run | pending | none yet |
| P3 | pending | not_run | pending | none yet |

## Next step

Revisar y aceptar P1; después P2 (Dockerfile + `image-builder` + `/system/rebuild`), que ya puede consumir `runner/setup.sh` y los pins de `versions.env` (`main` @ `40bc3bf`). Nota para P3 (del informe de P1): `gh auth login --with-token` valida online, así que la prueba con credenciales necesitará un stub de `gh` o token real.

## Evidence and tracking

- Decisiones registradas en la memoria de decisiones del hub: `2026-11-19-imagen-runner-agentes-opcion-a` (pendiente de volcar al guardar aprobada), D-A..D-F de este plan.
- Sin issue remoto; el progreso local es esta tabla.
