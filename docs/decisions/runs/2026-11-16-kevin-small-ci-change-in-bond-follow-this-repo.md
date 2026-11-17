---
agent: "kevin"
kind: "pi"
branch: "chore/release-oidc"
base: "main@82b1d91"
orchestrator: "claude/reviewer-1"
started_at: "2026-11-16T16:02:59Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-11-16T16:02:59Z**

Small CI change in bond (follow this repo's AGENTS.md): make .github/workflows/release.yml publish to npm ONLY through trusted publishing (OIDC), without NPM_TOKEN. Context: the 1.15.0 release failed with EOTP/E403 because the 'Publicar en npm' step is gated on the NPM_TOKEN secret and writes it into ~/.npmrc, so npm used the token (blocked by the package's 2FA policy) instead of OIDC; the user has configured the trusted publisher on npmjs (repo jmanuelcorral/bond, workflow release.yml). Do: remove the '¿Hay NPM_TOKEN?' gate and the token write; keep id-token: write and Node 24 (npm >= 11.5.1); write an .npmrc with only '@jmanuelcorral:registry=https://registry.npmjs.org/' (no auth token) or pass the registry explicitly; keep 'npm publish <same tgz> --access public --provenance' and the SHA256SUMS check; keep the post-publish availability check as a warning. Update the comments, docs that mention NPM_TOKEN for publishing (AGENTS.md release notes, docs if any) and add a '## Sin publicar' CHANGELOG entry ('La release publica en npm por trusted publishing (OIDC), sin token'). Validate the YAML (e.g. with 'bun -e' parsing or actionlint if installed). Run 'bun test'. If it passes, one commit (ci), no push, no tag, no version bump. Short report with commit SHA and the final publish step.

[equipo vertical] Trabajas en repos/bond, en la rama chore/release-oidc del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


