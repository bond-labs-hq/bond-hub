---
name: "2026-11-25-bond-app-ticket-desde-pr"
description: "En «Nuevo ticket», abrir un ticket desde una PR o rama remota de GitHub o Azure DevOps (buscarla, traer sus datos) y que el run trabaje sobre esa rama y actualice la misma PR; si la PR es de un hub, montar también las ramas de sus repos con sus PRs asociadas"
created_at: "2026-11-25T12:30:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-11-25T14:45:00Z"
---

# Tickets desde una PR o rama remota (GitHub y Azure DevOps, también hubs)

## Fuente y revisión

- Identificador del plan: `bond-app-ticket-desde-pr`.
- Fuente: conversación del 2026-11-25 («en el "Nuevo Ticket" quiero que podamos "crear el ticket de cero" o revisar un ticket que está en una PR/Rama remota… buscar en github/azureDevops y recupere los datos… inicializar la imagen con el clone de esa PR… si la PR es de un hub, hemos de clonar las ramas de ese hub en el docker (debería haber PR asociadas también)»).
- Elecciones del usuario (2026-11-25): el agente **trabaja en la rama** de la PR y al entregar hace push a ella (la PR se actualiza); las PRs de hub se soportan en **GitHub y Azure DevOps**.
- Revisión revisada: bond-app `main` en `060f419`; bond `main` en `314b4e3` (1.16.8).
- Aprobación: «me parece bien vamos!» (usuario, 2026-11-25), sobre el borrador con D1-D7 y las fases P1-P6.

## Objetivo

En «Nuevo ticket» se elige «De cero» o «Desde una PR». Desde una PR se busca (o se pega la URL de) una PR abierta o una rama remota de GitHub o Azure DevOps; bond-app trae título, descripción, rama, base y repo, y el ticket queda ligado a ella. El run hace checkout de esa rama (no crea `feat/<id>`), el agente trabaja sobre ella y la entrega hace push a la misma rama, con lo que la PR existente se actualiza. Si la PR es de un hub (repo con `hub.toml`), el run monta el hub en la rama de la PR y cada repo del hub en la misma rama cuando existe en remoto, y enseña y actualiza las PRs asociadas de esos repos.

## Alcance y exclusiones

- En: búsqueda y resolución de PRs y ramas (clientes de GitHub y Azure, endpoints), campo de origen en el ticket, checkout de rama existente al arrancar, entrega por fast-forward a esa rama, UI del alta, modo hub desde PR (GitHub y Azure, lo que implica llevar el modo hub a Azure).
- Se conserva: el alta «de cero» tal cual; el modo hub actual desde un hub o una lista de repos; las barreras de push (`assertPushTarget`, sin force, sin `.github/workflows`).
- Fuera: PRs de forks (no hay push a la rama del fork: se listan marcadas y no se pueden elegir); revisión solo-comentario sin push; cambiar títulos o descripciones de PRs existentes; subir punteros de submódulos del hub (`bond hub bump`) automáticamente; cambios en bond CLI (ver D5).

## Contexto verificado

- Alta: `createWhat`/`createWhere`/`createWho` en `app/mods/bond-board/main.js:1605-1758`; validación `validateNewTicket` (`model.js:477`); `POST /tickets` nunca envía `target_branch`. Patrón de búsqueda reutilizable: lista con estados de carga/error y `pickIssue` (`main.js:1619-1648`, `:1376`), búsqueda con debounce (`suggestReposSoon`, `:1419`).
- Ticket: `src/types.ts:79-146`, tabla `tickets` (`src/db/database.ts:32-57`, migraciones `:184-209`); `ticket-repo.ts` acepta un `target_branch` dado si difiere de las bases; id desde el issue (`gh-…`/`jira-…`) o `ticket-<uuid8>`.
- Clientes: GitHub (`src/runner/github-client.ts`) y Azure (`src/runner/azure-devops-client.ts`) solo buscan PR en la entrega (422/409 → PR abierta existente); no listan PRs ni ramas. Azure: un solo org con PAT (`settings-repo.ts:306`).
- Arranque (`orchestrator.ts:3283-3325`): `runner-clone` clona completo; si `origin/<target>` existe falla salvo `allow_existing_remote_branch`, y aun así hace `checkout -B <target> origin/<base>` (descarta la rama remota).
- Entrega (`orchestrator.ts:1394-1592`, `delivery.ts:113-198`): commit en `target_branch`, `PUSH_SCRIPT` sin force y exige ir por delante de la base, pero no hace fetch de la rama destino; `openPullRequest` crea o enlaza la PR abierta con mismo head/base.
- Hub (`src/core/hub.ts`, `hub-session.ts`, `orchestrator.ts:2228-2446`): solo GitHub (`isHub`, montaje de repos, entrega con `this.github`); monta repos en `/workspace/repos/<n>` en su base y los submódulos en el sha que fija el hub; el líder lanza `bond team <rama> --repos …` en el contenedor. Las PRs de un hub solo se enlazan por una línea con nombres de repos (`delivery.ts:207`).
- bond CLI: `bond team` en un hub usa la rama local si existe (`git worktree add <path> <rama>`), si no la crea desde la base; no mira `origin/<rama>` (`cli/team.mts:431-433`, `515-517`). bond no tiene código de PRs.

## Decisiones, dependencias y riesgos

- D1 — Un ticket desde PR trabaja en la rama de la PR y entrega con push a esa rama; la PR existente se actualiza y se enlaza en el run (usuario, 2026-11-25). [`2026-11-25-un-ticket-desde-pr-trabaja-en-la-rama-de-la-pr-y-la-actualiza-con-push`](../decisions/2026-11-25-un-ticket-desde-pr-trabaja-en-la-rama-de-la-pr-y-la-actualiza-con-push.md)
- D2 — PRs de hub en GitHub y Azure DevOps; eso exige llevar el modo hub (detectar `hub.toml`, montar repos, entregar) a Azure (usuario, 2026-11-25). [`2026-11-25-prs-de-hub-en-github-y-azure-devops-llevando-el-modo-hub-a-azure`](../decisions/2026-11-25-prs-de-hub-en-github-y-azure-devops-llevando-el-modo-hub-a-azure.md)
- D3 — El ticket guarda el origen en `source_pr_url` (nuevo, opcional) y usa `target_branch` = rama de la PR y `base_branch` = destino de la PR; id `<host>-<repo>-pr-<n>` (p. ej. `gh-bond-app-pr-42`, `az-api-pr-17`) o, para una rama sin PR, `ticket-<uuid8>`. Un segundo ticket para la misma PR se rechaza como con los issues. (usuario, 2026-11-25) [`2026-11-25-el-ticket-guarda-la-pr-de-origen-en-source-pr-url-con-id-host-repo-pr-n`](../decisions/2026-11-25-el-ticket-guarda-la-pr-de-origen-en-source-pr-url-con-id-host-repo-pr-n.md)
- D4 — Al arrancar, si el ticket viene de PR o rama: `checkout -B <rama> origin/<rama>` (no desde la base); antes de entregar, `PUSH_SCRIPT` hace fetch de `origin/<rama>` y exige fast-forward; si la rama remota avanzó entre medias, la entrega falla con un mensaje claro y nunca fuerza. (usuario, 2026-11-25) [`2026-11-25-checkout-de-la-rama-remota-al-arrancar-y-entrega-solo-por-fast-forward`](../decisions/2026-11-25-checkout-de-la-rama-remota-al-arrancar-y-entrega-solo-por-fast-forward.md)
- D5 — Hub desde PR sin tocar bond: bond-app clona el hub en la rama de la PR y, en cada repo donde `origin/<rama>` existe, crea la rama local `<rama>` desde `origin/<rama>` (el clon queda en la base); `bond team` ya usa la rama local si existe. Los repos sin esa rama arrancan de su base como hoy. (usuario, 2026-11-25) [`2026-11-25-hub-desde-pr-ramas-locales-desde-origin-en-cada-repo-sin-cambiar-bond`](../decisions/2026-11-25-hub-desde-pr-ramas-locales-desde-origin-en-cada-repo-sin-cambiar-bond.md)
- D6 — PRs asociadas de un hub: las que tienen como head la misma rama en cada repo del hub (GitHub `pulls?head=`, Azure `searchCriteria.sourceRefName`); se enseñan en el alta y se enlazan en `repo_states` del run; la entrega las actualiza (push) y abre PR en los repos que no la tenían. (usuario, 2026-11-25) [`2026-11-25-prs-asociadas-de-un-hub-misma-rama-como-head-en-cada-repo`](../decisions/2026-11-25-prs-asociadas-de-un-hub-misma-rama-como-head-en-cada-repo.md)
- D7 — Búsqueda: GitHub, PRs abiertas que te implican (`search/issues` con `is:pr is:open involves:@me`) o de un `owner/repo`; Azure, PRs activas del proyecto/repo elegido (`_apis/git/pullrequests`); siempre se puede pegar la URL de una PR o de una rama. La API exacta de Azure se confirma en P1. (usuario, 2026-11-25) [`2026-11-25-busqueda-de-prs-github-involves-me-u-owner-repo-azure-por-proyecto-o-repo-y-url-pegada`](../decisions/2026-11-25-busqueda-de-prs-github-involves-me-u-owner-repo-azure-por-proyecto-o-repo-y-url-pegada.md)
- D8 — Vertical desde una PR, solo con un hub existente: si la PR es del hub, se monta el hub en esa rama; si es de un repo que está en un hub, el alta propone los hubs que listan ese repo y el usuario elige uno. Del hub entran todos sus repos: los que tienen la rama en remoto, en ella (D5), y el resto en su base. Las PRs asociadas (D6) se buscan solo en los repos del hub; una PR con la misma rama en un repo fuera del hub no entra. Sin hub, ticket de un solo repo (usuario, 2026-11-25, tras ver que en Azure los verticales son ramas con el mismo nombre en varios repos y que `ismHUB` no las tiene) [`2026-11-25-vertical-desde-una-pr-solo-con-un-hub-existente`](../decisions/2026-11-25-vertical-desde-una-pr-solo-con-un-hub-existente.md)
- Contexto añadido (2026-11-25): el `hub.toml` de `veltechai/NAVIS/ismHUB` declara los repos con URL relativa al remoto del hub (`url = "../navis-graph-retrieval-api-python"`, `link = "submodule"`, base `develop`); hoy `hub-session.ts` salta todo repo cuya URL no sea de GitHub, así que esos repos no se montarían.
- Riesgo: PR de fork → se lista marcada «fork, solo lectura» y no se puede elegir (sin push posible).
- Riesgo: hub en Azure con repos de otro org u otro host que el PAT no cubre → esos repos se tratan como hoy los no-GitHub: hueco reportado en el análisis, no error.
- Riesgo: el PAT de Azure en el clon de varios repos del hub: sigue por stdin de `runner-clone`, nunca por `-e`.
- Seguridad: las barreras de push siguen (`assertPushTarget`/`assertHubPushTarget` solo a la rama del ticket); con PR, la rama permitida es la de la PR y nunca la base.

## Fases

### P1: resolver y buscar PRs y ramas remotas (API)

- Resultado: la API resuelve una URL de PR o rama (GitHub o Azure) a sus datos y busca PRs abiertas; el ticket puede crearse ligado a una PR.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: ninguna.
- Contratos afectados: nuevos métodos en los clientes (`getPullRequest`, `searchPullRequests`, `findPullRequestByHead`, `getBranch`); nuevos endpoints `GET /api/v1/prs/search?q&repo` y `GET /api/v1/prs/resolve?url`, que devuelven `{url, number, title, body, head, base, repo_url, host, is_fork, state, is_hub}`; columna `tickets.source_pr_url` (migración) y `CreateTicketInput.source_pr_url`; id de ticket por PR (D3).
- Criterios de aceptación: resuelve PRs y ramas de GitHub y de Azure (`dev.azure.com` y `visualstudio.com`); marca forks y PRs cerradas; `POST /tickets` con `source_pr_url` toma rama, base y repo de la PR, rechaza forks, PRs cerradas y un segundo ticket para la misma PR; errores `github_*`/`azure_*` como los actuales; nunca devuelve tokens.
- Acciones:
  - [x] Clientes, endpoints, migración y validación con pruebas unitarias (fetch falso, como `tests/unit/issues-assigned.test.ts` y `azure-repos.test.ts`).
  - [x] Documentación de la API (README) y CHANGELOG.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test` en bond-app.
- Riesgos y recuperación: migración aditiva (columna nula); se revierte con el commit.

### P2: el run trabaja sobre la rama de la PR y la actualiza (repo único)

- Resultado: un ticket desde PR o rama arranca con la rama remota en el checkout y la entrega empuja a esa rama; la PR se enlaza en el run.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P1.
- Contratos afectados: `startRun` (checkout de rama existente según D4), `PUSH_SCRIPT` (fetch de la rama destino y fast-forward), prompt del agente (le dice que trabaja sobre la PR `<url>`, con su título y descripción como historia), evento `run.pr_opened` con `created: false`.
- Criterios de aceptación: en GitHub y Azure el checkout contiene los commits de la PR; los commits del agente llegan a la misma rama sin force; si la rama remota avanzó, la entrega falla sin perder el bundle y con mensaje; un ticket de cero se comporta igual que hoy (prueba de regresión); las barreras de push no permiten la base.
- Acciones:
  - [x] Cambios en orquestador y scripts de entrega, con pruebas unitarias.
  - [x] Prueba de integración con un remoto git local (sin red, como las actuales) que simule la rama de la PR y un avance remoto.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test`; `npm run test:integration` (Docker, hc en sesión propia, imagen del runner).
- Riesgos y recuperación: solo afecta a tickets con `source_pr_url` o rama existente; sin ellos el camino es el de hoy.

### P3: «Nuevo ticket» con «De cero» o «Desde una PR»

- Resultado: el alta tiene un selector al principio; «Desde una PR» enseña una búsqueda (GitHub y Azure) y el campo para pegar la URL, y al elegir rellena Qué y Dónde; el resumen dice «PR #n · rama X → base».
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P1 (contrato de la API); puede ir en paralelo con P2.
- Contratos afectados: `app/mods/bond-board/main.js` y `model.js` (`validateNewTicket` con `source_pr_url`, `launchSummary`).
- Criterios de aceptación: búsqueda con debounce, estados de carga/error/vacío y chips de host; las PRs de fork salen deshabilitadas; al elegir una PR, título e historia salen de la PR y son editables, repo/rama/base quedan fijos; «De cero» queda igual; sin colores fijos; textos en español.
- Acciones:
  - [x] UI y modelo con pruebas de `tests/ui` (spec de `herdr-app check`) y `brand.test.ts`.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:ui`; instalar los mods (`BOND_APP_DATA_DIR=/tmp/bond-agy-preview npm run app:install`) y revisar el alta en la app.
- Riesgos y recuperación: solo UI; se revierte con el commit.

### P4: modo hub en Azure DevOps

- Resultado: un hub alojado en Azure Repos (o con repos en Azure) funciona en bond-app como uno de GitHub: se detecta, se montan sus repos y la entrega abre PRs en Azure.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: ninguna (independiente de P1-P3).
- Contratos afectados: detección de hub en Azure (`hub.toml` por la API de items; `isHub` del cliente de Azure ya existe desde P1), validación de `hub_url` con URLs de Azure (y quitar la negativa `source_azure_hub` de `createTicketFromSource`), resolución de URLs relativas de `hub.toml` (`../repo`, como las resuelve git para submódulos) contra el remoto del hub, en GitHub y en Azure; `mountRepos` y la entrega del hub usando `repoAccessFor` por repo (GitHub o Azure) en vez de `this.github`; `/repos/devcontainer` (o su equivalente) para que el alta detecte un hub de Azure.
- Criterios de aceptación: hub de Azure detectado en el alta; un `hub.toml` con URLs relativas monta sus repos (prueba con el formato de `ismHUB`); montaje con el PAT por stdin; repos de otro org quedan como hueco reportado; entrega por repo con su host; los hubs de GitHub siguen igual (regresión).
- Acciones:
  - [x] Cambios con pruebas unitarias; prueba de integración del montaje con remotos locales.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:integration`.
- Riesgos y recuperación: aditivo sobre el modo hub; GitHub conserva su camino.

### P5: PR de un hub: ramas de sus repos y PRs asociadas

- Resultado (D8): elegir la PR de un hub monta el hub en la rama de la PR; elegir la PR de un repo que está en un hub propone ese hub (o los hubs que lo listan) y, elegido, lo monta. En los dos casos cada repo del hub va en la misma rama cuando existe en remoto y en su base si no; el alta y el run enseñan las PRs asociadas (solo de los repos del hub); la entrega actualiza esas PRs y abre las que falten. Sin hub, la PR queda como ticket de un solo repo.
- Repositorio: `jmanuelcorral/bond-app`.
- Dependencias: P1, P2 y P4.
- Contratos afectados: `resolve` devuelve `hub: {repos: [{name, url, branch_exists, pr_url}]}` y, para la PR de un repo, `hubs: [{url, name}]` (hubs conocidos que listan ese repo: los de la organización de Azure con `hub.toml` y los de GitHub en favoritos o recientes, con caché); `POST /tickets` acepta `source_pr_url` + `hub_url` para elegir el hub; montaje del hub según D5; `repo_states` con la PR de cada repo; cuerpo de PR con enlaces a las PRs hermanas (URLs, no solo nombres).
- Criterios de aceptación: con un hub de prueba (GitHub y Azure, remotos locales en la integración), `bond team <rama>` en el contenedor usa la rama existente de cada repo; los repos sin la rama arrancan de su base; la entrega no fuerza y no sube punteros de submódulos; las PRs asociadas aparecen en el alta y en el panel del run.
- Acciones:
  - [x] Resolución de PRs asociadas, montaje, entrega y UI del alta (lista de PRs asociadas), con pruebas.
  - [x] Ejecutar las comprobaciones y registrar resultados.
  - [ ] Presentar evidencia y parar para revisión.
- Verificación: `npm run typecheck && npm test && npm run test:ui && npm run test:integration`.
- Riesgos y recuperación: solo tickets de hub desde PR; el modo hub normal no cambia.

### P6: versión de bond-app

- Resultado: release con P1-P5 (CHANGELOG, tag, workflow, staging de npm); push y tag solo con aprobación expresa.
- Dependencias: P1-P5 aceptadas.

## Progreso (planes locales)

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | `4aa9436`; `npm run typecheck` limpio; `npm test` 446/446 (6 nuevas en `tests/unit/pr-source.test.ts`) |
| P2 | implemented | passed | pending | agy (kevin), `bcf0a63`, merge `5176b8e` + `8a247c7`; en `main` integrado: typecheck limpio, `npm test` 451/451, prueba de integración del checkout de la PR en verde |
| P3 | implemented | passed | pending | agy (stuart), `6f8cde3`, merge `c13df8a`; en `main` integrado: `npm run test:ui` 110/110 |
| P4 | implemented | passed | pending | agy (bob), `8e53548`, merge `2f0c535`; `npm test` 456/456; integración `hub-azure-mount` en verde |
| P5 | implemented | passed | pending | agy (dave), `49593d3`, merge `dec4db3`; `npm test` 460/460, `test:ui` 110/110, integración `hub-pr-mount` en verde; resolución real contra `veltechai/NAVIS` |
| P6 | pending | not_run | pending | none yet |

## Siguiente paso

Probar en la app un ticket desde la PR de un repo de `ismHUB` (P1-P5 integradas en `main` de bond-app, sin push, orquestador de desarrollo reiniciado) y revisar las fases; después, P6 (versión), que necesita aprobación para tag y push. P1 y P4 pueden ir en paralelo (no comparten ficheros salvo `azure-devops-client.ts`), y P2 y P3 en paralelo tras P1.

## Evidencia y seguimiento

- P1 (2026-11-25): `src/core/pr-source.ts` (URLs de PR/rama e id), métodos nuevos en `github-client.ts` y `azure-devops-client.ts`, `resolveSource`/`searchPullRequests`/`createTicketFromSource` y `SourceError` en `orchestrator.ts`, `GET /api/v1/prs/search`, `GET /api/v1/prs/resolve` y `source_pr_url` en `POST /tickets` (`app.ts`), columna `tickets.source_pr_url`. Ajuste sobre D3: el id de GitHub lleva el owner (`gh-<owner>-<repo>-pr-<n>`, como los de issues) y el de Azure la organización (`az-<org>-pr-<n>`, Azure numera las PRs por organización), para no chocar entre repos homónimos. Hasta P2, lanzar un ticket así falla con «Remote branch already exists» (no pisa la rama).
- P2 (2026-11-25, agy/kevin, `bcf0a63`): `startRun` hace `checkout -B <rama> origin/<rama>` si el ticket tiene `source_pr_url` (sin el aviso de rama existente); `PUSH_SCRIPT` hace `ls-remote` y fetch de la rama y exige fast-forward (salida 9, no se reintenta, el bundle se conserva); el prompt inicial nombra la PR. Al integrar se añadió `bondify: false` a su prueba de integración (`8a247c7`): con bondify, `bond init` añade un commit encima del de la PR.
- P3 (2026-11-25, agy/stuart, `6f8cde3`): selector «De cero» | «Desde una PR» en el alta, búsqueda (`owner/repo` + palabras) o URL pegada, forks y cerradas deshabilitadas con motivo, repo y ramas fijos, errores `source_*`/`github_*`/`azure_*` en español.
- Integración (2026-11-25): merges `5176b8e` y `c13df8a` en `main` de bond-app (conflicto solo en `CHANGELOG.md`); runs en `docs/decisions/runs/2026-11-25-{kevin,stuart}-…` (`63d2edb`). Fuera de alcance: la prueba de integración previa «clones offline … origin/base_branch» falla igual que antes de P2 por el commit de bondify; las redes de prueba vacías de Docker se borraron para poder ejecutar la integración.
- P4 (2026-11-25, agy/bob, `8e53548`): `resolveHubRepoUrl` (URLs relativas de `hub.toml` como git), tokens por repo en `hub-session.ts` (repo sin credencial = hueco), `hub_url` de Azure, entrega del hub por host con `repoAccessFor`, detección de hub de Azure en `/repos/devcontainer?url=`; se quitó la negativa `source_azure_hub`.
- P5 (2026-11-25, agy/dave, `49593d3`): `resolve` devuelve `hub` (repos con rama/PR) y, para la PR de un repo, `hubs` (hubs de la organización de Azure o de favoritos/recientes de GitHub que listan el repo, con caché de `hub.toml`); `POST /tickets` con `source_pr_url` + `hub_url`; montaje con ramas locales desde `origin/<rama>` en el hub y en los repos que la tienen; cuerpo de PR con enlaces a las PRs hermanas; alta con selector de hub y lista de repos.
- Prueba real (2026-11-25, orquestador de desarrollo): la PR `ismHUB#3766` resuelve como hub (4 repos en `develop`); la rama `feat/trazas-graph-retrieval` de `navis-graph-retrieval-api-python` resuelve como su PR #3739, propone `ismHUB` y marca ese repo con rama y PR (los otros 3 en su base). Primera resolución de un repo ~6 s (recorre los repos de la organización buscando `hub.toml`), luego en caché.
- Arreglo aparte (`7058220`): seis pruebas de `tests/unit/jira-p2.test.ts` arrancaban runs con el Docker real y cada `npm test` dejaba un contenedor y su red (27 contenedores `bond-app-runner:p5` del ticket de prueba `ISSUE-77`, instancia `3d0f18654b19`), lo que agotó las subredes de Docker; ahora usan un cliente que rechaza, y se borraron esos contenedores y redes.
