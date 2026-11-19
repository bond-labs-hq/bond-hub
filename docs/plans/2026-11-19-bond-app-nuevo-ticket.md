---
name: "2026-11-19-bond-app-nuevo-ticket"
description: "Diálogo «Nuevo ticket» ligado a issues: buscar la issue propia en GitHub (y después Jira) en vez de pegar la URL, con id de ticket y rama derivados de la issue y título automático editable."
created_at: "2026-11-19T06:58:45Z"
has_completed_all_phases: false
---

# Nuevo ticket por issue: búsqueda en GitHub/Jira e id derivado

## Source and revision

- Plan identifier: `bond-app-nuevo-ticket`.
- Source: petición del usuario el 2026-11-19 tras aceptar el plan `2026-11-19-bond-app-primer-arranque`.
- Reviewed revision: bond-app `main` en `294aba4` (v0.1.4; la rama `plan/bond-app-primer-arranque` con `409f46d` aún sin integrar — este plan la toma como base si ya está integrada).
- Reference repository and branch: `repos/bond-app`, rama `main`.
- Approval: aprobado por el usuario el 2026-11-19: «tus propuestas valen, añade tambien que el titulo "se genere" de forma automatica a partir del ticket, pero que sea editable». Su mensaje inicial: «me sobran la descripcion, el encargo y la verificacion […] no pegar la url a la issue, si no seleccionar el provider (github o jira) y "buscar" la issue […] una vez "conectado" a github o jira, busquemos la issue (las asignadas a nosotros y que esten abiertas o ready) y eso devuelva la URL y el "id de la issue" que es en lo que nos basamos para hacer la feature branch y el id del ticket».

## Goal

Crear un ticket desde una issue real: elegir proveedor, buscar entre las issues asignadas a uno (abiertas; las `ready` primero), seleccionar una y que de ahí salgan la URL, el id del ticket y la rama del run, con el título rellenado automáticamente desde la issue y editable. Fuera del diálogo Descripción, Encargo y Verificación.

## Scope and exclusions

Cambia: diálogo `create` de `app/mods/bond-board/main.js`, `validateNewTicket`/`createTicket` en `model.js`, `GitHubClient` (`src/runner/github-client.ts`), HTTP del orquestador (`src/server/app.ts`), `TicketRepository`/creación de ticket (`src/db/ticket-repo.ts`), ajustes (credenciales Jira en P3), tests unitarios y de `tests/ui`.

No cambia: el resto del ciclo del run (registro de issue al lanzar con `gh` en el host, orquestador `2467+`), los campos `description`/`prompt`/`verify_commands` de la API (siguen existiendo, opcionales; simplemente el diálogo ya no los pide — el `story` lo da la issue al lanzar), el modo "sin issue" (ticket suelto sigue siendo posible), ni la publicación/versioneo.

## Verified context

- Observado: el diálogo `create` define los campos en `bond-board/main.js:104-116` y los pinta en `renderCreate` (`main.js:1065`): título, URL de issue, dónde trabaja, base/tope/timeout, agente, motor de equipo, Descripción, Encargo y Verificación.
- Observado: `validateNewTicket` (`app/mods/bond-board/model.js:447`) valida la issue con regex solo de GitHub (`.../issues/<n>`) y la acepta opcional.
- Observado: al lanzar, el orquestador lee la issue en el host con la sesión de gh (`src/core/orchestrator.ts:2467-2485`): `story = issue.title + body`, y `title = ticket.title || issue.title`. Con issue enlazada, Descripción/Encargo del diálogo son en la práctica redundantes.
- Observado: `TicketRepository.create` (`src/db/ticket-repo.ts:154`) genera `id = input.id || ticket-<uuid8>` y `target_branch = input.target_branch || feat/<id>` — acepta id y rama explícitos, así que derivarlas de la issue es un cambio pequeño de contrato de creación.
- Observado: `GitHubClient` (`src/runner/github-client.ts:32`) ya llama a la REST API con el token del usuario y tiene `getIssue`; no tiene listado de issues asignadas.
- Observado: la sesión de GitHub del usuario se guarda desde Ajustes (`bond-settings/main.js:90` → `PUT /settings/github {token, login}`; `settings-repo.ts:88`, D20). No hay nada de Jira en el repo.
- Observado: el HTTP del orquestador es un router propio en `src/server/app.ts` (`/api/v1/tickets` en 132); no hay ningún endpoint de issues.

## Decisions, dependencies, and risks

- D1 — Id de ticket y rama derivados de la issue: con issue enlazada, `id = gh-<owner>-<repo>-<n>` y `target_branch = feat/<owner>-<repo>-<n>` (Jira en P3: `jira-<PROY>-<n>` / `feat/jira-<PROY>-<n>`). Sin issue se mantiene `ticket-<uuid8>` actual. Únicos entre repos del hub y trazables. (usuario, 2026-11-19: «tus propuestas valen») — registro: `docs/decisions/2026-11-19-id-de-ticket-y-rama-derivados-de-la-issue-gh-owner-repo-n.md`.
- D2 — Filtro de búsqueda: issues **asignadas al usuario y abiertas**; las que llevan `ready` (etiqueta en GitHub; estado "Ready" en Jira) salen primero y marcadas. Búsqueda por texto de título en el diálogo. (usuario, 2026-11-19) — registro: `docs/decisions/2026-11-19-busqueda-de-issues-asignadas-abiertas-con-ready-prioritario-fuera-descripcion-encargo-verificacion.md`.
- D3 — Jira Cloud: credenciales en Ajustes (URL del sitio, email, API token) con el mismo trato que el token de gh — fichero 0600 en el dataDir, nunca env ni compartido; JQL `assignee = currentUser() AND statusCategory != Done`. (usuario, 2026-11-19: «tus propuestas valen») — registro: `docs/decisions/2026-11-19-jira-cloud-credenciales-en-ajustes-con-el-mismo-regimen-secreto-que-el-token-de-gh.md`.
- D4 — El título se rellena automáticamente desde la issue seleccionada y sigue siendo editable (campo título normal, prefijado). (usuario, 2026-11-19) — registro: `docs/decisions/2026-11-19-titulo-del-ticket-automatico-desde-la-issue-seleccionada-y-editable.md`.
- Dependencias: P2 depende de P1 (endpoint de búsqueda y derivación de id); P3 depende de P1 y P2. La sesión de gh ya configurada es prerrequisito de la búsqueda GitHub (si no, aviso en el diálogo).
- Riesgos: colisión de id si dos tickets enlazan la misma issue (se rechaza en creación con error claro); `GET /issues/assigned` puede traer muchas issues (paginar `per_page=100` y filtrar en cliente); credenciales Jira — mismo régimen secreto que gh, sin loggear el token; no tocar la ventana del usuario al probar los diálogos.

## Phases

### P1: backend — búsqueda de issues e id derivado

- Outcome: `GET /api/v1/issues/assigned?provider=github` devuelve las issues asignadas al usuario con la sesión de gh de Ajustes, y `POST /tickets` con `issue_url` deriva id y rama de la issue.
- Owning repository: `repos/bond-app`.
- Dependencies: ninguna.
- Affected contracts: endpoint nuevo `GET /api/v1/issues/assigned` → `{ ok, provider, login, issues: [{ url, number, owner, repo, title, labels, ready, updated_at }] }` (sin sesión: `409` con `github_not_configured`); creación de ticket: con `issue_url` válida y sin `id`/`target_branch` explícitos, `id = gh-<owner>-<repo>-<n>`, `target_branch = feat/<owner>-<repo>-<n>`, y id repetido se rechaza; `GitHubClient.listAssigned(token)`.
- Repos: bond-app
- Acceptance criteria:
  1. `GitHubClient.listAssigned` llama a `GET /issues/assigned?state=open&per_page=100` y mapea `{url, number, owner, repo, title, labels, ready (etiqueta `ready`), updated_at}`; propaga errores de token/404 como `github_not_configured` u `github_api_error`.
  2. `GET /api/v1/issues/assigned?provider=github` usa la credencial de `settings-repo` (D20); sin credencial, `409 { error: "github_not_configured" }`; requiere el token de la API local como el resto de endpoints.
  3. Con `issue_url` de GitHub, `POST /tickets` crea el ticket con `gh-<owner>-<repo>-<n>` y rama `feat/<owner>-<repo>-<n>`; con id ya existente responde error claro; sin `issue_url` el comportamiento actual no cambia.
  4. Tests unitarios (lista mapeada con fetch simulado, derivación id/rama, colisión, endpoint sin sesión) y `npm run typecheck && npm test` en verde.
- Actions:
  - [x] `listAssigned` en `GitHubClient`.
  - [x] Endpoint en `src/server/app.ts` + lectura de credencial gh.
  - [x] Derivación de `id`/`target_branch` en la creación (ticket-repo o handler) + rechazo de colisión.
  - [x] Tests unitarios; verificaciones.
- Verification: `npm ci --ignore-scripts`, `npm run typecheck`, `npm test` en el worktree de la rama.
- Risks and recovery: si `per_page=100` no basta, paginar igual que `getIssue`; rollback puntual del endpoint (no toca rutas existentes).

### P2: diálogo «Nuevo ticket» rediseñado (GitHub)

- Outcome: en «Nuevo ticket» no están Descripción, Encargo ni Verificación; se busca la propia issue en GitHub y al seleccionarla quedan title (automático, editable), repo, issue enlazada y badge con el id derivado; sigue habiendo modo sin issue.
- Owning repository: `repos/bond-app`.
- Dependencies: P1.
- Affected contracts: `validateNewTicket` (ya no recibe `description`/`prompt`/`verify` del diálogo; `issue_url` sigue opcional), props del diálogo `create`; el diálogo muestra estados `loading`/`error` de la búsqueda.
- Repos: bond-app
- Acceptance criteria:
  1. El diálogo pinta: Título, Proveedor (GitHub activo; Jira deshabilitado «P3») + Buscar, dónde trabaja, base/tope/timeout, agente (y motor si aplica); no pinta Descripción, Encargo ni Verificación, y `validateNewTicket` sigue aceptando tickets sin esos campos.
  2. «Buscar» consulta `/api/v1/issues/assigned` y lista `#n · título [repo]`, las `ready` primero con marca; filtro de texto por título en vivo; sin sesión de gh, aviso «conecta GitHub en Ajustes» con el botón de abrir Ajustes; selección única.
  3. Al seleccionar: `title` se rellena con el título de la issue y queda editable, el repo del modo `repo` se rellena con `https://github.com/<owner>/<repo>`, y el diálogo muestra el badge `gh-<owner>-<repo>-<n>`; «quitar issue» vuelve al estado sin issue.
  4. `Crear ticket` envía `issue_url` y el backend deriva id/rama (P1); el badge del diálogo coincide con el id del ticket creado.
  5. Tests de spec en `tests/ui` (diálogo sin los campos fuera, flujo de búsqueda con API simulada por scratch-copy, badge y relleno) y `herdr-app check` del mod; `npm run typecheck && npm test && npm run test:ui` en verde.
- Actions:
  - [x] Quitar los tres campos del estado `fields`, de `create()` y de `renderCreate`.
  - [x] Sección Proveedor + Buscar con lista filtrable y estados de carga/error/vacío.
  - [x] Relleno de título/repo/badge al elegir issue; opción de quitar la issue.
  - [x] Tests de spec y ajuste de los existentes; verificaciones.
- Verification: como P1, más `npm run test:ui` y `herdr-app check app/mods/bond-board`; revisión visual del usuario en su ventana.
- Risks and recovery: la lista de issues puede tardar — spinner y botón deshabilitado mientras; si la REST de GitHub no trae alguna issue (repos compartidos), la issue sigue alcanzable por URL manual en una línea «pegar URL» secundaria.

### P3: Jira — conexión y búsqueda

- Outcome: con credenciales de Jira Cloud en Ajustes, el diálogo puede buscar issues Jira asignadas igual que GitHub, con ids `jira-<PROY>-<n>`.
- Owning repository: `repos/bond-app`.
- Dependencies: P1, P2.
- Affected contracts: `PUT/GET/DELETE /settings/jira` `{site, email}` + token secreto (fichero 0600 en el dataDir, igual que gh, D20); `GET /api/v1/issues/assigned?provider=jira`; derivación `jira-<PROY>-<n>` en la creación; badge y regex de validación para URLs de Jira (`https://<site>/browse/<PROY>-<n>`).
- Repos: bond-app
- Acceptance criteria:
  1. Ajustes permite guardar/borrar credenciales Jira (sitio, email, API token) con el mismo trato secreto que gh (sin logs ni env; 0600); `GET /settings/jira` no devuelve el token, solo `{configured, site, email}`.
  2. `provider=jira` ejecuta JQL `assignee = currentUser() AND statusCategory != Done ORDER BY rank` con Basic auth y mapea a la misma forma que GitHub (`url = https://<site>/browse/<KEY>`, `ready` por estado "Ready").
  3. Con issue Jira, el ticket se crea con `jira-<PROY>-<n>` y rama `feat/jira-<PROY>-<n>`; el diálogo habilita el proveedor solo cuando `configured`.
  4. Tests: mapeo JQL/respuesta con fetch simulado, credenciales (no se exponen en GET), derivación de id, diálogo con provider activo por scratch-copy; suite completa en verde.
- Actions:
  - [ ] `JiraClient` (search + mapeo) y credenciales en `settings-repo` + rutas `/settings/jira`.
  - [ ] `provider=jira` en `/api/v1/issues/assigned` y derivación `jira-` en creación.
  - [ ] Panel de Ajustes (bond-settings) y desbloqueo del selector en bond-board.
  - [ ] Tests y verificaciones.
- Verification: `npm run typecheck && npm test && npm run test:ui` + `herdr-app check` de bond-board y bond-settings; prueba manual del usuario con su Jira real (aceptada por él al citar D3).
- Risks and recovery: Jira Server/DC no cubierto (decidido Cloud); si el JQL por `rank` falla en algún tenant, caer a `ORDER BY updated DESC`.

## Progress (local plans only)

| Phase | Implementation | Verification | Review | Evidence |
| --- | --- | --- | --- | --- |
| P1 | implemented (commit `ca7013c` en `plan/bond-app-nuevo-ticket`) | passed | accepted (usuario eligió mensaje de commit, 2026-11-19) | typecheck OK; `npm test` 207/207 (nuevo `tests/unit/issues-assigned.test.ts` 8/8: mapeo `listAssigned`, PRs fuera, ready primero, derivación id/rama, colisión, endpoint 409/400/502); `npm run test:ui` 50/50 |
| P2 | implemented (sin comitear aún en `plan/bond-app-nuevo-ticket`) | passed | pending | typecheck OK; `npm test` 207/207; `npm run test:ui` 51/51 (nuevo it del diálogo: campos fuera, badge `gh-org-repo-42` + rama, panel con filas y ready, aviso sin sesión con «Abrir Ajustes»); `herdr-app check` OK en los 6 mods. Issue elegida rellena título (editable), repo del modo repo y badge; URL manual sigue vía «Usar URL» |
| P3 | pending | not_run | pending | none yet |

last_implementation_at: 2026-11-19T08:05:00Z

## Next step

P1 comiteada (`ca7013c`); P2 implementada en el árbol de `plan/bond-app-nuevo-ticket` pendiente de mensaje de commit elegido por el usuario. Siguiente tras aceptar P2: comitear y P3 (Jira) en la misma rama. Alternativa: parar.

Nota P2: el plan pedía botón «abrir Ajustes» solo en el aviso de falta de sesión; implementado (`iss-open-settings`, `layout.toggle` del bloque settings). El proveedor Jira queda visible deshabilitado con nota «llega en su fase del plan» hasta P3.

## Evidence and tracking

Sin issues en GitHub. Decisiones D1–D4 registradas en la memoria de decisiones del hub. Progreso en la tabla superior.

## Optional handoff to another skill

El plan no se autoriza a sí mismo. Para pasar a `plan-execute`: objetivo, fase, contratos, criterios, comprobaciones y la aprobación del usuario citada arriba.
