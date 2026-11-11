---
agent: "kevin"
kind: "claude"
branch: "plan/bond-app-p3"
base: "main@b54dd1c"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-11T06:32:54Z"
finished_at: "2026-11-11T06:56:48Z"
status: "reported"
commits:
  - "e405b53 feat(P3): make herdr-app the bond-app frontend with hc run sessions"
decisions:
  - "2026-11-11-bond-app-p3-la-imagen-lleva-hc-fijado-y-no-herdr-la-sesion-del-run-es-una-maquina-de-hc-bond-run-con-el-agente-en-su-terminal"
  - "2026-11-11-bond-app-p3-dos-mods-bond-board-y-bond-settings-con-api-js-copiado-instalados-por-npm-run-app-install-con-marcador-y-sin-copiar-el-token"
  - "2026-11-11-bond-app-el-frontend-es-herdr-app-con-layout-y-mods-propios-y-la-sesion-del-run-se-abre-con-hc-por-docker-exec"
---

## Request

**2026-11-11T06:32:54Z**

Use the plan-execute skill to implement only P3 (frontend en herdr-app) of docs/plans/2026-11-10-bond-app.md in the bond-hub hub (revision 8c8bb84; read it from /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md). Treat the plan as read-only and report progress in your answer. Read decision D19 (/home/jose/gitrepos/bond-hub/docs/decisions/2026-11-11-bond-app-el-frontend-es-herdr-app-con-layout-y-mods-propios-y-la-sesion-del-run-se-abre-con-hc-por-docker-exec.md) first.

Context from the hub spike (2026-11-11), already verified: 'hc machine add --via "docker exec -i -u runner -w /home/runner <ctr> sh -c" --name <n> --install' connects to a container hardened like P1 (cap-drop ALL + caps, no-new-privileges) without SSH; 'hc run --on <n> --bg --json -- <cmd>' starts a terminal there (address <n>/t1); hc send/read work; herdr-app shows the machine and 'terminal.peek' opens its terminal. A minimal mod that fetches /api/v1/tickets with the D13 token works: see /home/jose/.config/herdr-app/mods/bond-board-spike/main.js as reference. Read 'herdr-app --skill', 'hc --skill' and /home/jose/.config/herdr-app/AGENTS.md plus its herdr.d.ts and gpui-kit.d.ts before writing mods. Installed: herdr-app 0.1.12, hc 0.1.17.

Boundaries:
- Keep the layout and mods inside the bond-app repo. Do not write to /home/jose/.config/herdr-app, do not open, restart or drive the user's herdr-app window, and do not edit or remove the user's mods. Validate with 'herdr-app check <repo mod folder>'; test the install command with HERDR_APP_HOME pointing to a temp dir.
- Do not touch the user's hc machine 'spike-hc', container 'spike-hc', or any hc terminal you did not start. Machines and containers your tests create must be removed by the tests.
- In bond-app's decision memory, record your non-trivial decisions with the decision-record skill. Also, with the user's words as --confirmed-by: reject the proposed decision 2026-11-10-bond-app-forma-de-servir-el-tablero-inyeccion-del-token-csp-con-nonce-endpoint-de-rebuild and supersede the SSH attach decision (D11) with a new accepted decision mirroring D19. User quote: «no quiero un segundo frontend, quiero que esto sea el frontend [...] BOND-APP es lo que hemos montado con ese frontend de herdr modificado (con layout personalizado y utilizando docker por detras)» (2026-11-11).
- Session cost cap for this whole task: 15 USD. Real paid agent runs are not needed; use bash or a stub agent inside containers.
- Do not leave background commands running when you end your turn; wait for tests to finish.

Stop rule (D16): the phase is accepted when my own verification passes, each criterion is met or pending with a stated reason, and the reviewer has no HIGH findings. Do not over-claim criteria: mark as pending anything you did not actually exercise (for example, live agent status from inside the container).

If all of the phase's verification passes, I explicitly authorize one commit on this branch with the git-conventional-commit skill, using the message you would recommend, with trailers Agent: and Decision:; do not push, open a PR or start another phase. If verification fails or is blocked, do not commit. End with a report: what changed, checks run and their results, acceptance criteria met or pending, risks, and the commit SHA or why there is none.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

P3 is implemented and committed as **`e405b53`** on `plan/bond-app-p3`, in `bond-app` only. Not pushed, no PR, no next phase. All my checks pass, but the guided test inside herdr-app is still pending: I couldn't drive your window. One decision-memory step is blocked and needs you (see the end). I left the plan file untouched and report progress here.

## What changed
- **herdr-app frontend (`app/`):**
  - A `bond` layout: board on top, active tab below, settings and agents on the right.
  - `bond-board` mod:
    - Shows the columns Ready, Running, Verifying, PR Ready, Blocked and Failed.
    - Cards show ticket, repo, branch, time, cost vs budget and agent state.
    - "Lanzar…" opens a dialog with the estimated cost and a masked field for the GitHub PAT; "Cancelar…" confirms first.
    - Clicking a running card opens its terminal with `terminal.peek`.
    - It polls the API every 3 s and shows a banner while the API is down.
  - `bond-settings` mod: which agents have a credential, renewing one, Rebuild, and the herdr-app/hc versions.
  - The mods read the API token from its file and never store it.
- **`npm run app:install`:**
  - Checks herdr-app ≥ 0.1.12 and hc ≥ 0.1.17, then copies the layout and mods into `HERDR_APP_HOME` (default `~/.config/herdr-app`).
  - Writes the token file's path into each mod, not the token.
  - Refuses to overwrite a mod or layout it didn't install, and doesn't switch your layout.
- **Runner image (moved to `runner/`):** hc 0.1.17 pinned by checksum. No sshd, no herdr, no published ports. herdr goes because bond only needs it for `launch`/`team`, which the run no longer uses.
- **Orchestrator:**
  - On start it registers the container as hc machine `bond-<run>` via `docker exec` and starts the agent in an hc terminal as `runner`.
  - The start fails if the agent exits immediately.
  - Teardown and reconcile remove the machine. Runs now carry `hc_machine` and `hc_terminal` instead of the SSH fields.
  - Rebuild only accepts `hc` together with its checksum, which fixes P2 debt N1.
- **Removed:** `web/`, `GET /`, `/runs/:id/ssh` and the SSH key code.
- **Decision memory:** the board-serving proposal is now rejected, and a new accepted decision mirrors D19, both with your quote. I also recorded two decisions of my own as `proposed`, waiting for you: the hc image and session design, and the mods and installer design.

## Checks (all run on the final code)

| Check | Result |
|---|---|
| `npm run typecheck` | OK |
| `npm test` | 55/55 |
| `npm run test:ui` | 15/15 (includes `herdr-app check` of every mod and every dialog view, and the installer against a temp home) |
| `npm run test:integration` | 20 pass, 2 skipped (paid and subscription-login tests, as before) |

- Integration ran with real Docker and hc, but in a throwaway hc session. Your hc session was never used, and afterwards it still lists only `spike-hc`. No containers or networks were left behind.
- The llamaswap test now runs pi through the run's hc terminal. That is a real agent on your self-hosted provider, at 0 USD.
- An independent review (subagent, read-only) found **no high findings**. I fixed two medium ones: a run whose agent dies at once used to stay "running", and hc machines of finished runs could be left behind. I also fixed two low ones: the installer only recognised its own files through `bond-board`, and it now warns if `BOND_APP_AUTH_TOKEN` is set. Each fix has a test. The plan's own review (pi · `flash-halogen`) hasn't run yet.

## Acceptance criteria
1. **Met in tests, pending in the app:** columns, launch only from the dialog, and a refresh never starts a run (no-auto-start test).
2. **Partly met:** card fields, ≤5 s polling and recovery after an API outage are tested on the board's data logic only. **Pending:** live agent status from inside the container. With a `bash` stand-in for the agent there is no status to show, so the card falls back to the run state.
3. **Met at hc level:** typing into the run's terminal runs as `runner` inside the container. **Pending:** opening it from a card in herdr-app.
4. **Met:** no sshd, no published ports, and after the run the machine, container and network are all gone.
5. **Partly met:** both views pass `herdr-app check` and use the P2 API. **Pending:** trying them in the window.
6. **Partly met:** every mod passes `herdr-app check`. **Pending:** screenshots. There's no headless display here and I wasn't allowed to use your window.
7. **Met:** the web board and SSH code are gone, and every suite passes.

## Risks
- The installed mods have never run inside a live herdr-app window: fetching the API and reading the token file are untested there.
- If hc's core restarts, machines and terminals disappear while containers keep running, and nothing re-registers them yet.
- The test sandbox changes `XDG_RUNTIME_DIR` for the whole test process, which would break the integration tests with rootless Docker. It's fine on this machine.
- An agent prompt is passed as a command-line argument: one starting with `-` or a very long one isn't handled.
- herdr-app and hc are on 0.1.x, so rerun `npm run app:install -- --check` after each update.
- Two empty temp folders of mine (`/tmp/tmp.*`) are left; the permission system blocked deleting them.

## Needs you
- **Replacing D11 is blocked.** bond won't let an agent supersede a decision recorded under the same identity it signs with, and both are `agent:claude/kevin`. I didn't fake the authorship. To finish it, run:
  `bond decisions supersede 2026-11-10-adjunto-a-la-sesion-de-herdr-del-contenedor-por-ssh-con-clave-efimera-por-run --by 2026-11-11-bond-app-el-frontend-es-herdr-app-con-layout-y-mods-propios-y-la-sesion-del-run-se-abre-con-hc-por-docker-exec`

**Next step:** do the guided manual test, then the pi review, before accepting P3. Run `npm start`, then `npm run app:install -- --check`, then switch herdr-app to the "bond" layout. Create a ticket, launch it with `BOND_APP_AGENT_COMMAND='["bash"]'`, watch the card change on its own, open the session and cancel. Take the screenshots with `herdr-app shot`. Reply «acepto P3» or «cambios: …».
