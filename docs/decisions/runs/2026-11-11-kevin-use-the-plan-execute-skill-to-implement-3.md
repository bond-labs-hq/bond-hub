---
agent: "kevin"
kind: "claude"
branch: "plan/bond-app-p5"
base: "main@732e31e"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-11T10:03:58Z"
finished_at: "2026-11-11T11:47:49Z"
status: "reported"
commits:
  - "135f4f3 feat(P5): mount or create a hub per run and analyse it before the team"
decisions:
  - "2026-11-11-bond-app-p5-montaje-del-hub-en-el-contenedor-con-un-clon-por-repo-por-stdin-y-analisis-antes-del-equipo"
  - "2026-11-11-bond-app-p5-la-imagen-vuelve-a-llevar-herdr-fijado-y-cada-run-puede-ser-un-hub-con-bond-team"
---

## Request

**2026-11-11T10:03:58Z**

Use the plan-execute skill to implement only P5 (hub en cada run, nuevo o existente) of the bond-hub plan /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md (revision 02ee598). Treat the plan as read-only and report progress in your answer. Read first: the P5 section (criteria 1-7, actions, risks), the known debt of P3 and P4, D19-D22 in /home/jose/gitrepos/bond-hub/docs/decisions/, and bond-app's decision memory (the image-without-herdr decision is now REJECTED by the user: each run must be able to host a bond team). bond-app main is 732e31e. Read 'bond hub --help' and its subcommands, and the bond-team skill, to see how hubs and vertical branches work; bond-hub itself (/home/jose/gitrepos/bond-hub/hub.toml) is a real example of an existing hub.

Order: start with the short spike (herdr TUI inside an hc terminal seen in herdr-app; bond hub sync and bond team without prompts inside the container). If it does not work, stop and report before building the rest. If bond itself needs changes, stop and report: they go in their own phase. If the phase turns out too large, you may stop after a coherent first half (hub mounting + analysis) with its own verification and commit, and report what remains.

Explicit user authorization (2026-11-11, asked whether you may create private test repos and push/open PRs only there, the user answered «si a las dos, dale»): you may create the PRIVATE repos jmanuelcorral/bond-app-sandbox-hub (a test hub with hub.toml), jmanuelcorral/bond-app-sandbox-2 and jmanuelcorral/bond-app-sandbox-3 with gh, and push branches and open/close PRs ONLY in those three and in jmanuelcorral/bond-app-sandbox. Clean up after tests: close test PRs and delete their remote branches (keep each repo's main and the repos themselves). Never push or open PRs in any other repo (including bond-app and bond-hub).

Agents in e2e: real pi with provider llamaswap (llamaswap/flash-halogen, 0 USD). No paid runs.

Boundaries (as before): do not write to ~/.config/herdr-app nor open, restart or drive the user's herdr-app window; validate mods with 'herdr-app check' and the installer with a temp HERDR_APP_HOME. For the herdr-inside-hc spike, render with hc read in a throwaway hc session, not in the user's window. Do not touch hc machine/container 'spike-hc', the user's default hc session, or the user's herdr session (this hub's panes). Tests remove what they create. Do not leave background commands running when you end your turn.

Decision memory: record non-trivial decisions in bond-app's memory with the decision-record skill; commits with Agent: and Decision: trailers.

Session cost cap for this whole task: 30 USD.

Stop rule (D16): the phase is accepted when my own verification passes, each criterion is met or pending with a stated reason, and the reviewer has no HIGH findings. Do not over-claim: mark as pending what you did not actually exercise.

If all verification passes, I explicitly authorize commits on this branch with the git-conventional-commit skill (one per coherent part); no push of bond-app, no PR in bond-app, no other phase. If verification fails or is blocked, do not commit the failing part. End with a report: what changed, spike result, checks and results, criteria met or pending, GitHub actions in the sandbox repos and their cleanup, risks, and the commit SHAs or why there are none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p5 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

## Informe P5 (primera mitad): hub en cada run

Hice la primera mitad que permitías: montaje del hub y análisis, y además el arranque de `bond team`. Quedan pendientes la entrega por repo (con el hub incluido) y la tarjeta con los PRs. No ha hecho falta cambiar `bond`. El plan no lo he tocado; el progreso va aquí. Commit **`135f4f3`** en `plan/bond-app-p5` (repos/bond-app), sin push.

### Resultado del spike: funciona
- La TUI de herdr 0.9.3 se dibuja dentro de una terminal de `hc` (200×120). La comprobé con `hc read` en una sesión de `hc` desechable, nunca en tu ventana. Se puede escribir en los paneles y el prefijo funciona (`ctrl+b v` parte el panel).
- Hubo dos cosas que dejaban el run esperando una respuesta. Las arreglé en la imagen:
  - El asistente de primer arranque de herdr: ahora va `onboarding = false` en su config.
  - La pregunta de confianza de carpeta de pi: ahora la imagen trae un `trust.json` para `/workspace` y los worktrees.
- `bond hub init/add/sync --yes`, `bond hub check`, `bond team --yes`, `bond team status --json` y `bond team prompt` funcionan sin preguntas dentro del contenedor, incluso cuando la rama ya existe en el hub.
- **No probado:** ver la sesión en la ventana real de herdr-app. Queda por comprobar que herdr-app no se quede con `ctrl+b`.

### Qué cambia
- **Ticket:** puede ser un solo repo (`repo_url`, el flujo de P4), una lista de repos (`repos`; con dos o más se crea un hub) o un hub existente (`hub_url` + `hub_base`). Los tickets antiguos se leen como una lista de un repo.
- **Imagen `bond-app-runner:p5`:** vuelve herdr v0.9.3 con su sha256 fijado, junto a hc 0.1.17. Sigue sin sshd ni puertos. «Rebuild» acepta `herdr` + `herdr_sha256`.
- **Montaje del hub:** el token sigue entrando solo por stdin, en un `runner-clone` por repo. Los submódulos se montan moviendo su clon a su ruta; los repos enlazados, con un `.bond/hub.local.toml` propio del contenedor.
- **Análisis (nuevo estado `analyzing`, evento `hub.analysis`):**
  - Comprobaciones fijas: `bond hub check`, repos sin url, fuera de GitHub o ilegibles con el token, bases que no existen, agentes que faltan.
  - Después, un agente de hub: pi en modo `-p`, con `--no-approve` y solo herramientas de lectura.
  - Si hay huecos, el run pasa a `blocked/hub_incomplete`. «Aprobar arreglos» (`POST /runs/:id/hub/approve`) pone la url que faltaba o hace `bond hub add`, lo commitea en la rama del run del hub y vuelve a analizar.
- **Equipo:** herdr arranca en la terminal de `hc` del run y en ella `bond team feat/<ticket> --yes --agent <agente>`, más el prompt del ticket.
- **Tarjeta:** muestra el hub, sus repos y el análisis, y tiene el botón «Aprobar arreglos…».
- **Memoria de decisiones:**
  - La imagen vuelve a llevar herdr: registrada **aceptada**, con tus palabras del plan.
  - El montaje del hub y el análisis: **propuesta**, pendiente de tu revisión.

### Comprobaciones
| Comprobación | Resultado |
| --- | --- |
| `npm run typecheck` | OK |
| `npm test` | 96/96 |
| `npm run test:ui` (incluye `herdr-app check` de cada mod) | 25/25 |
| `npm run test:integration` con los e2e de P4 y P5 | 32 pasan, 2 omitidas (las de siempre: proveedor de pago y logins concurrentes) |

### Criterios de P5
| # | Estado | Detalle |
| --- | --- | --- |
| 1 | **Cumplido, con una salvedad** | En el e2e con pi real, el hub de prueba se monta, el análisis sale «listo» y `bond team` abre un agente pi por repo en `feat/<ticket>`. Salvedad: la comprobación `agentes` de `bond hub check` falla, porque los `bond.toml` piden 7 agentes y la imagen solo trae pi. El análisis la trata como aviso. Todas las demás comprobaciones pasan. |
| 2 | **Cumplido** | Un ticket con dos repos crea el hub y llega al mismo punto (e2e). |
| 3 | **Cumplido** | Dos casos reales: un repo sin url (lo detectan las comprobaciones fijas) y un repo que la historia nombra (lo detecta el agente pi real). En ambos el run queda bloqueado sin herdr, sin worktrees y sin terminal; «Aprobar arreglos» lo completa y arranca el equipo. Un hub completo pasa sin pararse. |
| 4 | **Pendiente** | El run expone la terminal de herdr en `hc`, pero no la he abierto en herdr-app (está fuera de los límites que me diste). |
| 5 | **Pendiente** | Segunda mitad: la entrega de un run con hub se rechaza a propósito con un 400. |
| 6 | **A medias** | Los tickets de un solo repo siguen funcionando: el e2e de P4 pasa. Faltan los tests negativos por repo, que van con la entrega. |
| 7 | **A medias** | Imagen cumplida (test de integración: herdr y hc fijados, sin sshd ni puertos) y `herdr-app check` pasa. La tarjeta enseña hub, repos y análisis, pero aún no los PRs. |

### Revisión
Hice una revisión independiente con un subagente Claude. Encontró 3 hallazgos altos, 5 medios y 4 bajos. **Corregí todos menos L1**, y para H1, H2, M3, M4 y M5 añadí tests que fallan sin la corrección:
- **H1:** el barrido periódico lanzaba un segundo análisis mientras se aplicaban los arreglos.
- **H2:** un repo de la lista que no se podía clonar desaparecía del hub sin aviso.
- **H3:** el watchdog mataba un montaje de muchos repos.
- **M1:** un submódulo vacío contaba como montado.
- **M2:** pi cargaba extensiones del hub, que aún no es de confianza.
- **M3:** una url de la que no se puede sacar un nombre de repo hacía fallar el run.
- **M4:** los agentes no coincidían con los que `bond team` arranca de verdad.
- **M5:** un PATCH parcial devolvía la base a `main`.
- **L2:** symlinks del hub podían desviar escrituras.
- **L3:** inyección de opciones en `bond team prompt`.
- **L4:** código muerto en el diálogo de aprobar.

La revisión del plan (pi · flash-halogen) no la he lanzado; queda pendiente.

### GitHub (solo en los repos sandbox autorizados)
- Creé los repos **privados** `bond-app-sandbox-2`, `-3` y `-hub`. El hub lleva `sandbox-2` como submódulo y `sandbox-3` como enlace con url. En `main` de 2 y 3 hay un commit de config de bond.
- Los tests empujaron una rama temporal `test/no-url-*` al hub y la borraron al acabar. No se abrió ningún PR en P5; los del e2e de P4 se cerraron y sus ramas se borraron.
- Estado final: los cuatro repos sandbox solo tienen `main` y 0 PRs abiertos.
- Limpieza local: 0 contenedores y 0 redes de bond-app, sin sesiones de `hc` de test, y la imagen del spike borrada. No queda nada corriendo en segundo plano.

### Riesgos y deuda
- **Agente distinto por repo:** no se admite (salvo que sea el mismo del ticket). `bond team` usa un solo `--agent` por rama, así que hace falta un cambio en `bond` (su propia fase).
- **Config de bond en repos que no la tienen:** `bond hub init/add/sync` commitea su config en el `main` local del repo. Si no se trata, acabaría dentro de los PRs de la segunda mitad.
- **L1 sin corregir:** si el orquestador se reinicia justo mientras arranca el equipo, el run falla con `team_launch_failed`.
- **Límites del contenedor:** el e2e pasó con los de producción (`2g`, 200 pids) y hasta 3 agentes pi. No he medido con más repos.
- **Coste de la sesión:** no puedo medirlo desde aquí.

**Siguiente paso recomendado:** que revises la evidencia, aceptes o rechaces la decisión propuesta y lances la revisión con pi · flash-halogen. Después, la segunda mitad de P5: entrega por repo y del hub, y PRs en la tarjeta.
