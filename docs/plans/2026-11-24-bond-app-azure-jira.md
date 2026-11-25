---
name: "2026-11-24-bond-app-azure-jira"
description: "bond-app con Azure Repos como origen del código y Jira Cloud como historia, con sus credenciales disponibles para los agentes del run; después, versión"
created_at: "2026-11-24T12:00:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-24T17:30:00Z"
---

# Azure Repos y Jira en bond-app

## Fuente y revisión

- Identificador del plan: `bond-app-azure-jira`.
- Fuente: conversación del 2026-11-24 («faltan 2 integraciones. Una con AzureDevOps. y otra con JIRA. Después de eso sacaremos versión»).
- Revisión revisada: bond-app `main` en `3ccb3b2`.
- Aprobación: «guarda y empieza P1. Si crees que se puede paralelizar. Ponemos a Pi y a Agy con el resto» (usuario, 2026-11-24), con las elecciones previas: Azure DevOps solo Azure Repos; Jira Cloud, issues como historia; PAT y API token en vez de OAuth; ambas credenciales inyectables en el contenedor (MCP de Jira, skills que revisan PR).

## Objetivo

Un ticket puede trabajar sobre un repo de Azure Repos (clon, push, PR y limpieza de ramas como con GitHub) y enlazar un issue de Jira Cloud como historia; el PAT de Azure DevOps y el API token de Jira llegan además a los agentes del run, para sus MCP y skills.

## Alcance y exclusiones

Cambia: un modelo de «host de repo» (github | azure) para validar URL, clonar, empujar, abrir PR y comprobar o borrar ramas; un «proveedor de historia» (github | jira) para enlazar y leer issues; Ajustes (secciones Azure DevOps y Jira); el lanzador de agentes (variables de entorno de credenciales); el alta de ticket (Jira en el diálogo); documentación y versión.

Se conserva: D7 (credenciales por stdin, nunca en `-e`, argumentos ni imagen), GitHub tal cual.

Excluido: work items de Azure Boards; mover estados o comentar en Jira; hubs con repos de Azure (mucha lógica de hub atada a GitHub; fase aparte si hace falta); OAuth.

## Contexto verificado (2026-11-24)

- GitHub está cableado en todas las capas: `validateGitHubUrl` (src/types.ts) en ticket-repo, hub, hub-session, delivery y orquestador; clon con `runner-clone.sh` (token por stdin, helper `x-access-token`); push en `delivery.ts` (`PUSH_SCRIPT`); PR con `GitHubClient.openPullRequest`; borrado con `remoteBranchExists`, `isBranchMerged`, `deleteRemoteBranch`. Credencial en la tabla `github_credential`. No hay campo de proveedor en el ticket.
- El diálogo de alta tiene el hueco «Jira (después)» (`issueProvider`).
- La imagen ya puede llevar `azure-cli` con la extensión `azure-devops` (grupo «cloud»).

## Decisiones, dependencias y riesgos

- Decisión aceptada: `docs/decisions/2026-11-24-azure-repos-y-jira-cloud-con-pat-y-api-token-inyectables-en-los-agentes.md`.
- Riesgo aceptado: con «Disponible para los agentes» activado (por defecto), cualquier agente del run puede usar el PAT y el API token con todos sus permisos. Ajustes recomienda el alcance mínimo del PAT.
- Dependencia: P1 y P2 comparten la base de credenciales para agentes (P0), que va primero.

## Fases

### P0: Base común: credenciales para los agentes del run

- Resultado: un mecanismo para que una credencial llegue como variables de entorno a los agentes del run (y a sus hijos, MCP y delegados) sin pasar por `docker -e`: ficheros `~/.config/bond-app/agent-env.d/<nombre>.env` (0600, por stdin) que el lanzador carga antes de arrancar el agente.
- Repositorio: bond-app. Dependencias: ninguna.
- Contrato (implementado): `Orchestrator.agentEnvSources()` devuelve `{name, vars}` por integración (P1 y P2 añaden la suya); `prepareAgentEnv` escribe `agent-env.sh` y un `agent-env.d/<name>.env` por fuente (`agentEnvFile`: `export NOMBRE='valor'`, nombres en mayúsculas, sin saltos de línea) antes de registrar la máquina hc; `viaCommandFor` carga `agent-env.sh` y luego ejecuta lo que manda hc, así que el core de hc y todas sus terminales (agente, delegados, MCP) heredan las variables. BASH_ENV descartado: bash lo ignora con stdin de socket.
- Criterios: tests del formato y la validación, del comando envuelto y de que nada sale por `docker inspect`.

### P1: Azure Repos (clon, push, PR, ramas) y PAT para los agentes

- Resultado: Ajustes → Azure DevOps (URL de la organización + PAT; comprobación al guardar; «Disponible para los agentes»); tickets con `https://dev.azure.com/<org>/<proyecto>/_git/<repo>` (o `<org>.visualstudio.com`); clon y push con el PAT por stdin; PR con la API REST de Azure Repos; preview y borrado de ramas; variables `AZURE_DEVOPS_ORG_URL`, `AZURE_DEVOPS_PAT`, `AZURE_DEVOPS_EXT_PAT` para los agentes.
- Repositorio: bond-app. Dependencias: P0.
- Criterios: tests de URL, clon, push, PR y ramas con cliente falso; run real sobre el repo de pruebas del usuario que acabe en PR.

### P2: Jira Cloud como historia y API token para los agentes

- Resultado: Ajustes → Jira (sitio, email, API token; comprobación con `/rest/api/3/myself`; «Disponible para los agentes»); alta de ticket con Jira: issues asignados abiertos y búsqueda por proyecto/texto, enlace `https://<sitio>.atlassian.net/browse/KEY-123`, historia = resumen + descripción (ADF a texto); lectura de la historia al arrancar si falta; variables `JIRA_URL`, `JIRA_USERNAME`, `JIRA_API_TOKEN` para los agentes.
- Repositorio: bond-app. Dependencias: P0. Independiente de P1 (otra rama).
- Criterios: tests de URL, búsqueda (JQL), conversión ADF y lectura con cliente falso; ticket real enlazado a un issue del sitio del usuario.

### P3: Versión

- Resultado: versión nueva de bond-app con CHANGELOG cerrado, etiqueta y publicación (con aprobación expresa del usuario para el push).
- Dependencias: P1 y P2.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P0 | implemented | passed | pending | bond-app `c617e3a`: `npm test` 387/387, `npm run test:ui` 108/108; hc real en sesión aislada: una terminal de la máquina ve las variables de `agent-env.d` |
| P1 | implemented | passed | pending | bond-app `65b5c4f`: unit y UI en verde; uso real: el run de NAV-4588 clona `veltechai/NAVIS/ismHUB` de Azure Repos con el PAT. Sin probar aún push y PR reales contra Azure |
| P2 | implemented | passed | passed | bond-app `3e1c4ef` (agy) + `02be05b` (arreglos de la revisión de pi), merge `b1d4e39`; decisión `2026-11-24-contratos-de-seguridad-y-formato-tras-la-revision-de-jira-p2`; real: búsqueda en velorumlabsai (asignadas a mí: 7) y ticket NAV-4588 con la issue como historia |
| P3 | implemented | passed | pending | bond-app v0.1.6 preparada (CHANGELOG cerrado, `package.json` 0.1.6), `npm run typecheck`, `npm test` 440/440, `npm run test:ui` 108/108, `npm pack --dry-run`; falta la etiqueta y el push (aprobación del usuario) |

## Siguiente paso

P3: con la aprobación del usuario, push de `main` y de la etiqueta `v0.1.6` (el workflow `release.yml` crea la release y deja el paquete en el staging de npm, que se aprueba con 2FA). Pendiente aparte: probar push y PR reales contra Azure Repos.

## Evidencia y seguimiento

Ver la tabla de progreso. Incluido además en v0.1.6: alta de ticket en tres bloques, pantalla principal rediseñada, modo claro y `timeout_minutes = 0` (sin timeout) por defecto (decisión `2026-11-24-timeout-minutes-0-significa-sin-timeout-y-es-el-default`).
