---
id: "2026-11-19-launcher-bond-tui-con-sondeo-y-fallback-pelado-en-el-orquestador"
title: "launcher bond tui con sondeo y fallback pelado en el orquestador"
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

D-G settled that runs launch through bond, but the image may lack a tui-capable bond and not every ticket repo is a bond repo (there bond would stop to offer interactive `bond init`, and the spike confirmed 1.15.0 lacked `tui` entirely).

## Decision

The P5 launcher wraps the agent as `bond tui --agent X -- [--model m] <prompt>` only when a container probe succeeds: bond binary present with `bond tui --help` OK AND `/workspace/repo/.bond/bond.toml` exists. Otherwise it falls back to the bare agent command (current behavior). `runner_launcher = "pi"` (RUNNER_LAUNCHER) disables the wrap unconditionally; an explicit BOND_APP_AGENT_COMMAND always wins.

## Consequences

Non-bond ticket repos keep the exact bare-pi behavior; bond-specific features (skills, sync, status bar) apply only to bond repos. Test fixtures that asserted the bare argv must pin runner_launcher: 'pi'. Probe adds one `docker exec` per agent-terminal start.
