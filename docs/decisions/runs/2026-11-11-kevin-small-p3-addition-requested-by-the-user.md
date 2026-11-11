---
agent: "kevin"
kind: "claude"
branch: "plan/bond-app-p3"
base: "main@b54dd1c"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-11T07:41:48Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-11-11T07:41:48Z**

Small P3 addition requested by the user (2026-11-11: «puedes poner bond en la barra de titulo de la ventana?»). herdr-app has no API to set the OS window title, so: in app/layouts/bond.json set root "titlebar": "none" and add a top block (about 34 px, window_drag: true) with a new mod app/mods/bond-titlebar that draws 'bond' as the title (theme colors, ui font), and on Linux/Windows draws minimize, maximize/restore and close buttons using window().buttons and the window.minimize / window.maximize / window.close commands (stop propagation on the buttons' mouse down; read the 'Root only' titlebar notes in /home/jose/.config/herdr-app/AGENTS.md and herdr.d.ts window()). Keep the rest of the layout as is. Make the installer handle the new mod like the others, extend test:ui (herdr-app check of bond-titlebar, layout validity), keep the same boundaries as before (do not write to ~/.config/herdr-app nor drive the window; I will reinstall and look at it). Run typecheck, npm test and npm run test:ui. If they pass, I authorize one more commit on this branch with the git-conventional-commit skill; no push. Reply with a short report: files, checks, commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


