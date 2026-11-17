---
agent: "kevin"
kind: "pi"
branch: "chore/packaging-1-16-3"
base: "main@190c2e8"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T07:02:18Z"
finished_at: "2026-11-17T07:14:26Z"
status: "reported"
commits:
  - "88d1d96 feat(packaging): note bond-app requirement in Homebrew and AUR"
  - "067b291 Regenerate packaging for 1.16.3"
  - "fd31384 docs: record decision on bond-app packaging notes"
decisions:
  - "2026-11-17-packaging-nota-de-bond-app-en-homebrew-caveats-y-aur-optdepends-nota"
---

## Request

**2026-11-17T07:02:18Z**

Packaging task in bond (follow this repo's AGENTS.md, Release section). bond 1.16.3 is released on GitHub (tag v1.16.3, with binaries and SHA256SUMS) and on npm. packaging/ is still at 1.14.0. Do: (1) regenerate packaging for 1.16.3 with 'bun scripts/packaging.mts' as AGENTS.md says (from the published release; never hand-edit packaging/); check that packaging/homebrew/bond.rb, packaging/aur/PKGBUILD and .SRCINFO say 1.16.3 and that their sha256 match the release's SHA256SUMS (download it with gh release download v1.16.3 -p SHA256SUMS into a temp dir). (2) Since 1.16.0 'bond app' needs the bond-app package, which the npm install brings as a dependency but the standalone binaries of Homebrew/AUR do not: in scripts/packaging.mts add a Homebrew 'caveats' block and an AUR optdepends/post-install note telling users to run 'npm install -g @jmanuelcorral/bond-app' to use 'bond app' (check first how 'bond app' reports a missing bond-app binary and keep the wording consistent); then regenerate again. Keep it short. (3) Run 'bun test'. If it passes, commit: one commit for the script change (if any) and one 'Regenerate packaging for 1.16.3'. Do NOT push, tag, publish to AUR, or touch the tap repo. Short report: changes, sha check, tests, SHAs.

[equipo vertical] Trabajas en repos/bond, en la rama chore/packaging-1-16-3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

## Resumen

**Cambios** (3 commits en `chore/packaging-1-16-3`, sin empujar):

- `88d1d96` `scripts/packaging.mts`: aviso de bond-app en el generador — `def caveats` en la fórmula Homebrew, y `optdepends` + nota en `package()` en el PKGBUILD de AUR. Redacción coherente con `app.missing` de `cli/messages.mts` (`npm install -g @jmanuelcorral/bond-app`).
- `067b291` `Regenerate packaging for 1.16.3`: `bond.rb`, `PKGBUILD` y `.SRCINFO` regenerados con `bun scripts/packaging.mts` desde la release publicada (nunca a mano).
- `fd31384` decisión registrada en `docs/decisions/` (queda *proposed* para tu aceptación).

**Comprobación SHA** (contra `gh release download v1.16.3 -p SHA256SUMS`):
- `bond.rb` 1.16.3: darwin-arm64 `ef4324e9…`, darwin-x64 `1efb9436…`, linux-arm64 `3863d37e…`, linux-x64 `c65bad21…` — **todos coinciden**.
- `PKGBUILD`/`.SRCINFO` 1.16.3: linux-x64 `c65bad21…`, linux-arm64 `3863d37e…`, LICENSE `561f047e…` — **coinciden** (verificado con script que compara con el SHA256SUMS descargado).

**Tests**: `bun test` → **781 pass, 0 fail**; `tsc -p .` OK. (El entorno partía sin `node_modules` — `npm ci` falla aquí con EALLOWREMOTETE en bond-app; usé `bun install` temporal y borré el `bun.lock` antes de commitear.)

No he empujado, ni etichetado, ni tocado AUR ni el tap.
