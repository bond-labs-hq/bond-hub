---
name: "2026-12-18-port-supervisor-bond-app-org"
description: "Portar todo el modo supervisor (núcleo P0-P3 del plan 2026-12-15-ejecucion-supervisor + rediseño supervisor-de-la-factoria) desde la línea legacy de bond-app al repo vivo bond-labs-hq/bond-app (fork Rust de herdr-app, mods en defaults/mods/)."
created_at: "2026-12-18T00:00:00Z"
last_implementation_at: "2026-12-21T00:00:00Z"
has_completed_all_phases: true
---

# Port del modo supervisor a bond-labs-hq/bond-app

## Source and revision

- Plan identifier: `2026-12-18-port-supervisor-bond-app-org`
- Source: decisión del usuario (2026-12-18): «portalo todo» — todo el trabajo del supervisor en bond-app debe vivir en el repo del org; modelos fijos: dev `llamaswap/gufo-qwen4`, revisor `llamaswap/gufo-inkling`.
- Repo destino: `bond-labs-hq/bond-app` (checkout local `/home/jose/gitrepos/bond-labs-hq/bond-app`, `main` = Bond 1.3.4, fork Rust de herdr-app; mods JS en `defaults/mods/`, i18n en `defaults/i18n/{es,en}/`, tests `npm run test:mods` y `npm run test:scripts`). Base del port: `1bec24c`.
- Referencia viva (solo lectura): línea legacy `/home/jose/gitrepos/bond-app` (`main` = `d8ffce0`), con la implementación completa: núcleo P0-P3 (commits 87fb547, 2c0a5b6, 45dacaf, 8656254, 9145693, 45a3512, 2e8ec86, 9fcfdaf) y rediseño `supervisor-de-la-factoria` (3382360, 78fecd7, bea6bd0, d47eb8a).
- Backend ya portado y en PR: `bond-labs-hq/bond-orchestrator#28` (API `/api/v1/supervisor/*`, sesión hc, vigilia, acciones, informes). El contrato de API es el de los planes `2026-12-15-ejecucion-supervisor.md` y `2026-12-18-supervisor-de-la-factoria` del hub (ambos completados, con Evidence).
- Approval: aprobado por el usuario en conversación (2026-12-18): «portalo todo usa a qwen4(port) y inkling(revision)».

## Goal

Que el modo supervisor (botón, panel, cola de propuestas, ajustes, check `supervisable`, y la capa de rediseño) exista en `bond-labs-hq/bond-app` siguiendo sus convenciones, contra el orquestador del PR #28.

## Qué es y qué no es

- **Es**: port de la UI del supervisor a los mods del org (`defaults/mods/bond-supervisor` nuevo + cambios en `bond-titlebar` y `bond-board`), con i18n es/en y tests del org.
- **No es**: un merge legacy→org (historias sin merge-base, mods divergidos); no toca el backend (ya está en bond-orchestrator#28); no toca la rama `master` del fork (copia de upstream); no porta la «zona de obras» (rama legacy `feat/supervisor-modo-obra`, fuera de alcance).

## Convenciones del repo destino (obligatorias)

- Seguir el `AGENTS.md` y `FORK.md` del org: nombres internos de upstream (`herdr.d.ts`, `import … from "herdr"`), identidad Bond en `defaults/mods/bond-*`.
- Los mods del org llaman al orquestador según su propio patrón (FORK.md: «The bond-* mods call the orchestrator's CLI as bond-orchestrator»); el dev debe seguir el patrón `api.js` vigente del org, no el del legacy, y adaptarse a las APIs del runtime 1.x (`api/`, `defaults/mods/bond-agents` como referencia reciente).
- Todo texto de UI pasa por i18n: `defaults/i18n/es/bond-supervisor.json` + `en` (y claves nuevas en `bond-titlebar`/`bond-board`).
- Brand: seguir el sistema `brand/` + `brand.js` vigente del org (TOKENS.md) para el mod nuevo; iconos SVG propios (el legacy trae `supervisor.svg` como referencia).
- Tests: `npm run test:mods` (node --test tests/mods/*.test.ts) y `npm run test:scripts` (bun test) en verde; añadir tests de los mods portados siguiendo el patrón de `tests/mods/`.

## Fases

### P1 — modo `bond-supervisor` (núcleo)

Repos: `bond-app`.

- [ ] Portar `app/mods/bond-supervisor/` (legacy `d8ffce0`) a `defaults/mods/bond-supervisor/`: panel con estado de sesión hc, cola de propuestas (Aprobar/Rechazar, 409, destructive por flag del orquestador), histórico, sección Factoría (GET /supervisor/status + digest de vigilia + visor de informes GET /supervisor/reports), ajustes (agente + modelo pi-only, on/off, YOLO con confirmación explícita, vigilia con intervalo y tope).
- [ ] Adaptar al patrón de mods del org (api/config/brand vigentes; sin copiar a ciegas los shared del legacy).
- [ ] i18n es/en del mod; icono `supervisor.svg`.
- [ ] Tests en `tests/mods/` (modelo, contrato de ajustes, cola, 409, badge/fallbacks) siguiendo el patrón del org.
- Verification: `npm run test:mods` y `npm run test:scripts` verdes; typecheck del repo si existe.

### P2 — `bond-titlebar` + `bond-board`

Repos: `bond-app`. Depende de P1.

- [ ] Botón «Supervisor» junto a «Agentes» en `defaults/mods/bond-titlebar/` + badge de propuestas pendientes (oculto/«?» en fallo de red, nunca N rancio).
- [ ] Check «Supervisable» en el form de alta de `defaults/mods/bond-board/`, marcado por defecto y persistido explícitamente (`body.supervisable`).
- [ ] Claves i18n es/en para titlebar/board; tests.
- Verification: ídem P1.

### P3 — rediseño `supervisor-de-la-factoria`

Repos: `bond-app`. Depende de P2. Referencia legacy: commits 3382360 (consola central), 78fecd7 (lateral decisiones/estado), bea6bd0 (espera por run en lateral), d47eb8a (delegados Dockerless en el espacio del ticket).

- [ ] Conversar con el supervisor desde la consola central del org (adaptable a su tablero de consolas vigente).
- [ ] Lateral del supervisor: decisiones y estado de la factoría; espera de cada run reflejada en el lateral.
- [ ] Delegados Dockerless: abrirlos en el espacio del ticket.
- [ ] i18n + tests.
- Verification: ídem P1.

## Progress

| Fase | Implementación | Verificación | Integración | Aceptación humana |
| --- | --- | --- | --- | --- |
| P1 | done (7664b02) | done (208/208 mods + 248/248 scripts + check + i18n Rust, binario desde fuente) | merged main (ff) | accepted (2026-12-21, user) |
| P2 | done (343cd77) | done (218/218 mods + 248/248 scripts, binario de main) | merged main (ff) | accepted (2026-12-21, user) |
| P3 | done (75bd1d6) | done (248/248 mods + 248/248 scripts + cargo 704/704, binario de main) | merged main (ff) + retoques cosméticos | accepted (2026-12-21, user) |

## Evidence

- **P2**: dev 343cd77 (revisión inkling APROBADA; menores: link `head` stale en la decisión de P2 y `defaults/AGENTS.md` sin mención del botón/flag — ambos se recogen en P3). Botón «Supervisor» + badge («?» en fallo, plural es/en) en titlebar; check «Supervisable» explícito en el alta. Verificación en main integrada: `test:mods` 218/218 y `test:scripts` 248/248 con binario compilado desde main.
- **P1**: dev 7664b02 (revisión inkling APROBADA con notas menores: decisión de port queda `proposed` con link stale a 50cb99c; `digestLines` hereda el matiz del legacy —corregir en P2/P3—; supervisor.svg versionado para el botón de P2). Verificación: `test:mods` 208/208 y `test:scripts` 248/248 contra binario compilado desde el mismo commit (dev y revisor), `bond-app check` passed, `cargo test -p bond-app` 704/704 (paridad i18n). En `main` integrada (ff a 7664b02): `test:scripts` 248/248 y `test:mods` **208/208** con binario compilado desde main (verificado post-integración). Con el binario release instalado (compilado 2026-12-14, anterior a main) 4 tests del supervisor dan mismatch: entorno, no regresión (el CI del repo compila desde fuente). El commit 50cb99c (config bond) quedó revisado y aceptado: sigue la convención del org.

- **P3**: dev 75bd1d6 (revisión inkling APROBADA; dos retoques cosméticos aplicados en main: puntuación en AGENTS.md y link `head` de la decisión P3). Consola central (conversar con el supervisor), lateral (decisiones + estado + espera por run), delegados Dockerless en el espacio del ticket; pulido de P1/P2 incluido (links stale, AGENTS.md, digestLines). Verificación en main: `test:mods` 248/248, `test:scripts` 248/248, `cargo test --bin bond-app` 704/704 con binario compilado desde main. Nota del dev: no probado en UI real (sandbox), cubierto por `bond-app check` y tests de cableado.

## Scope and exclusions

- **Incluye**: los tres puntos de arriba; i18n; tests del org.
- **Excluye**: backend (bond-orchestrator#28); «zona de obras» (`feat/supervisor-modo-obra` legacy); rama `master` del fork; la línea legacy queda congelada como referencia.