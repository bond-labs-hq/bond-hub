---
agent: "kevin"
kind: "pi"
branch: "ci/staged-release"
base: "main@2320e38"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-17T06:26:57Z"
finished_at: "2026-11-17T06:29:53Z"
status: "reported"
commits:
  - "383793a ci(release): publish to npm via staged publishing on v*.*.* tags"
  - "3860576 docs(decisions): record staged publishing release decision"
decisions:
  - "2026-11-17-publish-bond-app-to-npm-via-staged-publishing-on-v-tags"
---

## Request

**2026-11-17T06:26:57Z**

Small CI task in bond-app (follow this repo's AGENTS.md). Add .github/workflows/release.yml that publishes @jmanuelcorral/bond-app to npm by STAGED PUBLISHING when a tag v*.*.* is pushed, modelled on the one bond already uses: read /home/jose/gitrepos/bond/.github/workflows/release.yml (read only, do not edit bond) and reuse its npm part. Requirements: (1) trigger on push of tags 'v*.*.*'; permissions contents: write, id-token: write; (2) setup-node with Node >= 22.15 and then make sure npm >= 11.15.0 (npm stage publish needs it; upgrade with npm i -g npm@latest if lower, then check and fail clearly otherwise); (3) check that the tag matches the version in package.json, and fail if not; (4) npm ci, typecheck and npm test (unit only; no integration, it needs docker and sandbox repos); (5) npm pack, then write '@jmanuelcorral:registry=https://registry.npmjs.org/' to ~/.npmrc, add '//registry.npmjs.org/:_authToken=${NPM_TOKEN}' only if secrets.NPM_TOKEN is set (otherwise rely on OIDC), and run 'npm stage publish <tgz> --access public --provenance --loglevel verbose'; extract the stage id from the output and write it plus the approve command ('npm stage approve <id>' or npmjs.com > Staged Packages) to $GITHUB_STEP_SUMMARY; (6) create a GitHub release for the tag with the .tgz attached (gh release create, notes from CHANGELOG if the repo has one, else generated notes). Make sure package.json has publishConfig/repository fields needed for provenance (repository.url must match github.com/jmanuelcorral/bond-app). Document the release procedure briefly in README or docs (bump version, tag, push tag, approve the stage with 2FA). Validate the YAML (e.g. actionlint if available, otherwise a YAML parse) and run typecheck and npm test locally. Do NOT bump the version, tag, push or publish. If all passes, one commit (ci). Do not touch the user's containers, hc machines, terminals or config. Short report: files changed, checks, commit SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama ci/staged-release del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report

## Informe

**Ficheros cambiados** (rama `ci/staged-release`, repo `repos/bond-app`):
- `.github/workflows/release.yml` (nuevo) — publicado por etapas modelado en el de bond (parte npm):
  - Detonador: push de tag `v*.*.*`; `contents: write`, `id-token: write`.
  - `setup-node` con `node-version: ">=22.15"`; paso que sube npm con `npm i -g npm@latest` si es < 11.15.0 y falla con mensaje claro si aún así no llega.
  - Comprueba tag == `version` de `package.json`.
  - `npm ci --ignore-scripts`, `npm run typecheck && npm test` (solo unitarios; integrado documentado que necesita Docker/sandboxes y no corre aquí).
  - `npm pack` → `dist/`, release de GitHub con el `.tgz` adjunto (notas del CHANGELOG si existe —ahora no, usa `--generate-notes`—; idempotente con `edit`/`upload --clobber` en reejecuciones).
  - `npm stage publish <tgz> --access public --provenance --loglevel verbose` con `~/.npmrc` fijando el registro de npmjs y el token solo si `NPM_TOKEN` está definido (si no, OIDC). Extrae el id de la etapa de la salida (`staged with id <uuid>`) y lo escribe en `$GITHUB_STEP_SUMMARY` con el comando `npm stage approve <id>` / alternativa en npmjs.com.
- `README.md` — sección «Publicar en npm» reescrita: subir versión → etiquetar `vX.Y.Z` y pushear → aprobar la etapa con 2FA.
- `docs/decisions/2026-11-17-...md` — decisión registrada (propuesta, para /accept).

**`package.json`**: no tocado — ya tenía `publishConfig` (public + registry npmjs) y `repository.url` = `git+https://github.com/jmanuelcorral/bond-app.git`, vale para procedencia.

**Comprobaciones**: actionlint 1.7.7 (descargado en /tmp) → exit 0 (sin shellcheck local, esa pasada omitida); parseo YAML OK; `npm run typecheck` limpio; `npm test` 156/156 en verde; `npm pack` prueba local OK (un único `.tgz`). Sin bump, sin tags, sin push, sin publicar.

**Commits**: `383793a` (el trabajo ci) y `3860576` (la decisión, viaja con la rama según la nota del equipo — dos commits porque la decisión se registró después y no amendenteé).

Pendiente para el primer uso real: dar de alta el publisher de confianza en npmjs (repo + `release.yml`) o definir el secret `NPM_TOKEN`.
