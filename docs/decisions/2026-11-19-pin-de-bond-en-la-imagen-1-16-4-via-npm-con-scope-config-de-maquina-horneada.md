---
id: "2026-11-19-pin-de-bond-en-la-imagen-1-16-4-via-npm-con-scope-config-de-maquina-horneada"
title: "pin de bond en la imagen: 1.16.4 via npm con scope, config de máquina horneada"
status: "proposed"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: ""
accepted_via: ""
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: a37480f"
---


## Context

D-H fixed bond by version but the spike found the previously baked 1.15.0 has no `tui` command, and P5 needs a fully baked, never-self-updating bond machine inside the container.

## Decision

Bond enters the image via setup.sh `--with-bond`, pinned BOND_VERSION=1.16.4 in runner/versions.env (first version with `bond tui`), installed from the scoped npm package @jmanuelcorral/bond (npm verifies tarball integrity). setup.sh also bakes the machine config non-interactively (`bond setup --yes --no-suggestions` as runner) and appends `[update] auto = false`. The Dockerfile no longer installs bond inline; empty `ARG BOND_VERSION` means "use the pin file".

## Consequences

Rebuilding an image needs network for the bond+supi npm installs. Upgrading bond means bumping versions.env and rebuilding; containers never self-update ([update] auto=false).
