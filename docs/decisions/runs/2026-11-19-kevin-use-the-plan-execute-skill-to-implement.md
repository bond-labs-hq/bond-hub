---
agent: "kevin"
kind: "pi"
branch: "plan/bond-app-runner-image-agentes-p1"
base: "main@1217afc"
orchestrator: "pi"
started_at: "2026-11-19T09:16:29Z"
finished_at: "2026-11-19T09:41:04Z"
status: "reported"
commits:
  - "40bc3bf feat(runner): setup.sh que hornea agentes, config y credenciales opcionales"
decisions:
  - "2026-11-19-runner-setup-sh-mecanismos-verificados-de-instalacion-config-y-credenciales-por-agente-d-c"
---

## Request

**2026-11-19T09:16:29Z**

Use the plan-execute skill to implement only P1 of /home/jose/gitrepos/bond-hub/docs/plans/2026-11-19-bond-app-runner-image-agentes.md (bond-app revision 1217afc). This is a linked worktree: treat the plan file as read-only and report progress in your answer. If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-runner-image-agentes-p1 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

# Informe P1 — `runner/setup.sh`

**Commit creado: `40bc3bf`** en `plan/bond-app-runner-image-agentes-p1` (base `1217afc`), árbol de trabajo limpio. No hecho push ni PR, no empezado P2.

## Qué he cambiado (7 ficheros nuevos, 848 líneas)

| Fichero | Qué |
|---|---|
| `runner/setup.sh` | Instalador: parsing estricto (`--agents`, `--config`, `--credentials`, `--help`), validación antes de tocar el sistema, bootstraps (curl → `sudo apt-get install -y` si es necesario), `SETUP_DRY_RUN=1` para pruebas sin red ni root |
| `runner/versions.env` | Pins de versión (fuente única): pi 1.5.1, claude 2.1.328, codex 0.170.0, copilot 1.0.114, agy=latest |
| `runner/config.example/` | Plantilla sin secretos: ejemplo del provider LAN de pi (192.0.2.10, RFC 5737) + README con tabla de rutas por agente |
| `runner/credentials.example.env` | Qué admite `--credentials` (`GH_TOKEN`, `CODEX_TOKEN`, `CLAUDE_TOKEN`) y qué rechaza a propósito (`COPILOT_TOKEN`, `AGY_TOKEN`) |
| `tests/unit/runner-setup.test.ts` | 15 tests que ejecutan el script real en bash con `SETUP_DRY_RUN` |
| `docs/decisions/2026-11-19-runner-setup-sh-…-d-c.md` | Decisión D-C verificada registrada con `bond decisions` (viaja con la rama, como pediste) |

## Qué he comprobado y resultados

- `npm run typecheck` → OK · `npm test` → **225/225** (incluidos los 15 nuevos) · `npm run test:ui` → 51/51 · `shellcheck` (docker) → limpio
- **Contenedor `node:22-bookworm-slim`** (base real del Dockerfile; Debian puro no tiene npm para instalar agentes): `--agents pi,copilot --config runner/config.example` completo → pi 1.5.1, copilot 1.0.114, gh 2.105.0, azure-cli 2.93.0 + `az devops -h` funcionando; claude/codex/agy **no** instalados; segunda pasada sin duplicar el manifiesto; usuario runner con `auth.json` 0600 `runner:runner` y valores ausentes del log
- **Contenedor `debian:bookworm-slim`**: JSON inválido rechazado (autoinstala python3 como validador), dry-run y validaciones OK
- Verificado en vivo que `gh auth login --with-token` valida el token contra api.github.com (token falso → build falla: fail-fast correcto)

## Criterios de aceptación P1

1. **Solo los agentes seleccionados** ✔ (prueba + contenedor: `pi copilot` deja los otros tres ausentes)
2. **Config por agente** ✔ (copia solo ficheros listados, 0644; JSON/TOML inválidos rechazados sin dejar ficheros; agente/carpetas desconocidas y subcarpetas no pedidas rechazadas)
3. **`--credentials`** ✔ (0644/644 rechazados; tokens solo por stdin/umask, nunca al log — comprobado grep antisecretos en el log del contenedor; fichero de config de token escrito con 0600)
4. **gh y az siempre** ✔ (en todos los runs, con `azure-devops`)
5. **Manifiesto `/opt/runner-agents`** ✔ (`agent=… version=… config_sha256=… credentials=…`)
6. **Idempotencia** ✔ (segunda pasada OK en contenedor y test)

## Riesgos / notas para P2

- **Pins frescos** (comprobados hoy contra la registry): claude 2.1.328 → 2.1.215 era erróneo en el plan; usa los de `versions.env`. Renovarlos al tocar la imagen.
- **copilot/agy sin fichero de credenciales** — confirmado (D-C registrada); quedan a la inyección por stdin. El formato exacto de claves de `~/.copilot/config.json` no es verificable offline (binario empaquetado); por eso `--credentials` rechaza `COPILOT_TOKEN` en vez de escribir un formato adivinado.
- El test de P3 con *fake tokens* chocará con la validación online de `gh auth login`: hará falta token real o un stub de `gh` en ese test.
- El instalador requiere entorno Debian/Ubuntu apt; en otras bases falla con error claro (futuro: `--no-apt`).
- En el mensaje del commit se me coló un errata menor en el cuerpo («ninguno dos soporta»); dime si quieres que lo enmiende (el skill de commit no permite `--amend` por mi cuenta).

Siguiente paso sugerido: revisar `40bc3bf` y, si te vale, pasar a **P2** (`imagen-runner.sh` + `docker build` con `AGENTS`/`CONFIG_DIR`) — o «para aquí».
