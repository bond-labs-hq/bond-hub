---
id: "2026-11-19-runner-az-se-omite-por-defecto-en-el-build-skip-az-gh-se-queda"
title: "Runner: az se omite por defecto en el build (--skip-az), gh se queda"
status: "accepted"
date: "2026-11-19"
decided_by: "agent:pi"
accepted_by: "\"que el build no este instalando az, ahora mismo no hace falta… para reconstruir la imagen ahora mismo solo tenemos github, jira y agentes tipo claude por lo que no hace falta az, revisa si hace falta inyectar az y si inyecta bien gh… usa skip az y skip gh y por defecto salten la instalacion de az… si no hace falta no la instalamos y si la necesitamos ya la instalamos en el futuro\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-19-bond-app-runner-image-agentes.md#p2"
  - "branch: main"
  - "head: a37480f"
---


## Context

El rebuild de la imagen se usa con agentes tipo Claude/GitHub y tickets GitHub/Jira; azure-cli + la extensión az devops son pesados y nadie los necesita hoy en el runner.

## Decision

runner/setup.sh acepta --skip-gh y --skip-az (por defecto instala ambas); el Dockerfile expone ARG SKIP_AZ/SKIP_GH y pasa --skip-az por defecto (SKIP_AZ=1), de modo que el rebuild normal de bond-app no arrastra azure-cli (~150 MB de Python) mientras no haya tickets de Azure DevOps. gh sigue dentro por defecto. El manifiesto refleja el estado real con líneas tool=gh|az installed=yes|skipped.

## Consequences

Si llegan tickets de Azure DevOps, el rebuild pasa skip_az:false y ya. La inyección de un PAT de Azure por run se haría entonces, igual que gh (stdin, sin tocar disco).
