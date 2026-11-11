---
agent: "kevin"
kind: "claude"
branch: "plan/bond-app-p3"
base: "main@b54dd1c"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-11T07:41:48Z"
finished_at: "2026-11-11T08:27:43Z"
status: "reported"
commits:
  - "e405b53 feat(P3): make herdr-app the bond-app frontend with hc run sessions"
  - "36f40ff feat(P3): show bond in its own window title bar"
  - "79b100d feat(P3): launch runs with the user's stored gh session"
decisions:
  - "2026-11-11-bond-app-p3-la-imagen-lleva-hc-fijado-y-no-herdr-la-sesion-del-run-es-una-maquina-de-hc-bond-run-con-el-agente-en-su-terminal"
  - "2026-11-11-bond-app-p3-dos-mods-bond-board-y-bond-settings-con-api-js-copiado-instalados-por-npm-run-app-install-con-marcador-y-sin-copiar-el-token"
  - "2026-11-11-bond-app-el-token-de-github-de-los-runs-sale-de-la-sesion-de-gh-del-usuario-guardado-por-el-orquestador-y-nunca-devuelto-por-la-api"
  - "2026-11-11-bond-app-el-frontend-es-herdr-app-con-layout-y-mods-propios-y-la-sesion-del-run-se-abre-con-hc-por-docker-exec"
---

## Request

**2026-11-11T07:41:48Z**

Small P3 addition requested by the user (2026-11-11: «puedes poner bond en la barra de titulo de la ventana?»). herdr-app has no API to set the OS window title, so: in app/layouts/bond.json set root "titlebar": "none" and add a top block (about 34 px, window_drag: true) with a new mod app/mods/bond-titlebar that draws 'bond' as the title (theme colors, ui font), and on Linux/Windows draws minimize, maximize/restore and close buttons using window().buttons and the window.minimize / window.maximize / window.close commands (stop propagation on the buttons' mouse down; read the 'Root only' titlebar notes in /home/jose/.config/herdr-app/AGENTS.md and herdr.d.ts window()). Keep the rest of the layout as is. Make the installer handle the new mod like the others, extend test:ui (herdr-app check of bond-titlebar, layout validity), keep the same boundaries as before (do not write to ~/.config/herdr-app nor drive the window; I will reinstall and look at it). Run typecheck, npm test and npm run test:ui. If they pass, I authorize one more commit on this branch with the git-conventional-commit skill; no push. Reply with a short report: files, checks, commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

---

**2026-11-11T08:17:34Z**

P3 addition (user decision D20, 2026-11-11; read /home/jose/gitrepos/bond-hub/docs/decisions/2026-11-11-bond-app-el-token-de-github-de-los-runs-sale-de-la-sesion-de-gh-del-usuario.md and the updated criterion 5 of P3 in /home/jose/gitrepos/bond-hub/docs/plans/2026-11-10-bond-app.md, revision 10f567a). Goal: launching a run must not ask the user to paste a GitHub token.

- bond-settings: a GitHub section showing whether a GitHub credential is stored (and its gh account login if cheap to get), with «Usar mi sesión de gh» (the mod runs 'gh auth token' on the host via exec and sends it to the orchestrator; never stores or logs it itself) and, if gh has no session, «Iniciar sesión» that opens a herdr-app terminal running 'gh auth login --web' (then the user presses «Usar mi sesión de gh»). Also «Quitar».
- Orchestrator: store the GitHub credential like agent credentials (0600 file in the data dir, never in the image, never returned by the API: only present/absent and login). Launch uses it when the request brings no token; if there is none, the launch is refused with a clear message and the dialog says to connect GitHub in Ajustes. Keep stdin injection (D8). An explicit token in the launch request may still override it.
- bond-board launch dialog: no token field when a credential is stored.
- Tests: unit/API for store, status without leaking the value, launch with stored credential, launch refused without one; secrets-isolation keeps asserting the token never reaches argv, inspect, docker logs or environ; herdr-app check of the new views. Use a fake token in tests; never read the real 'gh auth token' in tests.
- Record the design in bond-app's decision memory if non-trivial, and supersede bond-app's copy of D5 (fine-grained PAT) if there is one, with the user's quote: «podemos "traspasarle el gh_auth" o hacer el login mas interactivo?», chose «Usar tu sesión de gh», «Ahora, dentro de P3».
- Same boundaries as before: do not write to ~/.config/herdr-app nor drive the window; I reinstall. The orchestrator I run on port 3000 for the manual test is mine: do not stop it.
Run typecheck, npm test, test:ui and test:integration; if all pass, I authorize one more commit on this branch with the git-conventional-commit skill; no push. Reply with a short report: files, checks, commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

Launching a run no longer asks for a GitHub token. It's committed as **`79b100d`** on `plan/bond-app-p3`, not pushed. The new buttons haven't been tried in a live herdr-app window yet; that's your check after reinstalling.

**What changed**
- **Ajustes (`bond-settings`)** has a GitHub section:
  - It shows whether a credential is stored and for which account.
  - It shows the host's own gh session, read with `gh auth status --json`, which never prints the token.
  - «Usar mi sesión de gh» runs `gh auth token` on the host and sends it straight to the orchestrator. The mod never keeps, shows or logs it.
  - «Iniciar sesión» (only if gh has no session) opens a herdr-app tab running `gh auth login --web`.
  - «Quitar» deletes the stored credential.
- **Orchestrator:**
  - The token is stored in the same 0600 SQLite database as the agent credentials, not a separate file; that keeps one place to protect.
  - New `GET/PUT/DELETE /api/v1/settings/github`. These only ever return whether a credential is stored and its login, never the token. Malformed tokens are rejected without being echoed.
  - At launch, a token sent in the request still wins; otherwise the stored one is used. It still reaches the container only by stdin.
  - With no credential, the launch is refused before anything is created, with a message pointing to Ajustes. The run stays `ready`, so it can be relaunched once GitHub is connected.
- **Launch dialog (`bond-board`):** the token field is gone. With a credential it says which account the clone uses; without one it says to connect GitHub in Ajustes and hides the launch button.
- **Decision memory:** bond-app had no copy of D5, so there was nothing to supersede. I recorded a new accepted decision mirroring D20, with your quote.

**Files**
- `src/db/database.ts`, `src/db/settings-repo.ts`, `src/types.ts`, `src/core/orchestrator.ts`, `src/server/app.ts`
- `app/mods/bond-board/main.js`, `app/mods/bond-settings/main.js`
- `tests/unit/api.test.ts`, `tests/ui/mods.test.ts`, `tests/integration/git-branch-clone.test.ts`, `tests/integration/secrets-isolation.test.ts`
- `README.md` and the new decision file in `docs/decisions/`

**Checks**

| Check | Result |
|---|---|
| `npm run typecheck` | OK |
| `npm test` | 58/58 |
| `npm run test:ui` | 17/17 |
| `npm run test:integration` | 22 pass, 2 skipped (the paid and subscription-login tests, as before) |

- Unit and API tests cover storing the credential, status responses that never contain the token, launching with it (it arrives only as the clone's stdin, never in a command line), the request token overriding it, and the refusal without one.
- `herdr-app check` passes for the launch dialog in three states and the GitHub section in three states.
- The integration tests clone with the stored credential through the real start path. The token doesn't show up in the container's command lines, environment, `docker inspect`, `docker logs`, files or git remote.
- Tests only use fake tokens and never call `gh auth token`.
- No containers, networks or hc sandboxes were left behind, your hc machines are unchanged, and your orchestrator on port 3000 is still up.
- `herdr-app check` of `bond-settings` runs the panel once. That reads your local token file, sends a read-only request to your orchestrator on port 3000 and runs `gh auth status` (no token). The board mod already made that same read-only request when checked.
