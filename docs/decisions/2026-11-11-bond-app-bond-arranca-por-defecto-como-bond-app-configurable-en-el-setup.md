---
id: "2026-11-11-bond-app-bond-arranca-por-defecto-como-bond-app-configurable-en-el-setup"
title: "bond-app: bond arranca por defecto como bond app, configurable en el setup"
status: "accepted"
date: "2026-11-11"
decided_by: "agent:claude/reviewer-1"
accepted_by: "«7.- Por defecto cuando arranquemos bond, el comportamiento sera bond app, pero sera algo que se configurara en el setup, asi controlamos el comportamiento.» (usuario, 2026-11-11)"
accepted_via: "user"
supersedes: "2026-11-10-bond-app-nombre-y-punto-de-entrada-propuesta"
superseded_by: ""
links:
  - "docs/plans/2026-11-10-bond-app.md"
  - "branch: main"
  - "head: 8d351c3"
---


## Context

P-D10 proponía bond-app como repo independiente y un subcomando bond app más adelante. Con D19 bond-app es el orquestador más herdr-app con el layout bond.

## Decision

Al arrancar bond sin subcomando, el comportamiento por defecto es bond app (orquestador y frontend de herdr-app). El setup de bond permite elegir otro comportamiento por defecto. bond-app sigue siendo un repo independiente.

## Rejected alternatives

Solo un subcomando explícito bond app: descartada por el usuario, quiere que sea el comportamiento por defecto. Fijo sin configuración: descartada, el setup lo controla.

## Consequences

Requiere trabajo en el repo bond (arranque por defecto y opción de setup) y una forma de lanzar el orquestador e instalar el layout desde bond. Queda como fase futura del plan.
