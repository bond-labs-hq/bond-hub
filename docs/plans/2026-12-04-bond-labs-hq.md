---
name: "2026-12-04-bond-labs-hq"
description: "Llevar bond, bond-app (como bond-orchestrator) y bond-hub a la organización bond-labs-hq como copias hasta el corte, con un bond-docs nuevo y un fork público de herdr-app como nuevo bond-app"
created_at: "2026-12-04T09:00:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-12-04T09:00:00Z"
---

# Organización bond-labs-hq y nuevo bond-app

## Fuente y revisión

- Identificador del plan: `bond-labs-hq`.
- Fuente: conversación del 2026-12-04 («Crear una nueva organizacion […] donde pueda "mover" todo esto, y hacer un fork de herdr-app, quitarle todo lo que no necesite y que sea el nuevo bond-app»).
- Aprobación: «bond-orchestrator me parece bien. publico. de momento el upstream. el mover es "copiar" hasta que todo este montado […] Haria un bond-docs con la web nueva y la documentacion» y «bond-labs-hq creada» (usuario, 2026-12-04).
- Revisión: bond `main` 1.17.1; bond-app `main`; herdr-app `herdrdev/herdr-app` `master` (push del 2026-12-03, Apache-2.0).
- Nombres: `bond-labs`, `bond-hq` y `bondlabs` estaban ocupados por organizaciones ajenas; se eligió `bond-labs-hq` (plan Free, el usuario es admin).

## Objetivo

Que bond viva en la organización `bond-labs-hq` sin romper a quien lo usa hoy: mientras se monta, los repos de `jmanuelcorral` siguen siendo los oficiales y la organización tiene copias. bond-app pasa a ser un fork público de herdr-app con la identidad de bond y lo que bond necesita; el orquestador actual se llama `bond-orchestrator`. La web y la documentación nuevas viven en `bond-docs`.

## Alcance y exclusiones

- En: copias de `bond`, `bond-app` → `bond-orchestrator` y `bond-hub`; repo `bond-docs`; fork `bond-app` de herdr-app; CI y releases en la organización; corte final.
- Fuera hasta el corte: tocar los repos de `jmanuelcorral` (salvo el sync normal de trabajo), los paquetes npm `@jmanuelcorral/*`, el tap `jmanuelcorral/tap` y la web actual.
- Fuera: fork de herdr-core (se usa el de upstream); los `bond-app-sandbox*`, `homebrew-tap` y `openteam` no se copian salvo decisión posterior.

## Decisiones

- La organización es `bond-labs-hq`.
- Mover es copiar: copia con historial (ramas y tags) y Actions desactivadas al copiar, para que los tags no disparen releases. Issues, PRs, releases y secretos no se copian; las issues abiertas se pasan en el corte con `gh issue transfer`.
- El bond-app actual (orquestador en Node) pasa a `bond-labs-hq/bond-orchestrator`.
- `bond-labs-hq/bond-app` es un fork público de `herdrdev/herdr-app` que sigue a upstream: `master` es copia exacta de upstream y el trabajo propio va en `main` (rama por defecto); herdr-core sigue siendo el de upstream.
- `bond-labs-hq/bond-docs` tiene la web nueva y la documentación (Pages de la organización); sustituye al `pages.yml` de bond tras el corte.

## Fases

### A1. Organización — hecho
Creada por el usuario desde la web.

### A2. Copias
`git clone --bare` de cada repo y `git push` de `refs/heads/*` y `refs/tags/*` a repos nuevos de la organización, con Actions desactivadas antes del push. Visibilidad: `bond` y `bond-orchestrator` públicos, `bond-hub` privado. Remoto `labs` en los clones locales.

### A3. Las copias publican aparte
Revisar en las copias: URLs `jmanuelcorral/...` (instaladores, docs, `hub.toml`, `repository` de `package.json`, imagen del runner, trusted publishing de npm), renombrado `bond-app` → `bond-orchestrator` en el orquestador, y destino de publicación (scope npm de la organización o solo pre-releases). Activar Actions cuando la CI no pueda publicar en los canales actuales.

### A4. bond-docs
Repo nuevo con la web y la documentación (`docs/` de bond y la del orquestador). Pages en la organización.

### B1. Fork
Fork público de `herdrdev/herdr-app` en la organización con nombre `bond-app`; `master` copia exacta de upstream, trabajo en `main` (por defecto). Clon local en `~/gitrepos/bond-app-next` (remotos `origin` y `upstream`).

### B2. Rebranding mínimo
Nombre de binario, bundle, id de la app y carpetas de configuración; iconos y temas de bond; layout de bond por defecto. Conservar `LICENSE` y `THIRD-PARTY-NOTICES` y marcar los ficheros modificados (Apache-2.0); quitar la marca «Herdr» de la interfaz.

### B3. Sin dependencias de herdr.dev
Desactivar telemetría (`src/telemetry.rs`), feedback (`src/feedback.rs`) y el actualizador (`src/update.rs`) o apuntarlo a las releases propias; instaladores de `distribution/` sin `releases.herdr.dev`.

### B4. bond de serie
`app/layouts`, `mods`, `themes` y `brand` de bond-orchestrator pasan a `defaults/` del fork; valorar que la app arranque y supervise el orquestador.

### B5. Recorte
Con una lista cerrada (candidatos: layouts ajenos como Herdr 98, WSL si no se usa, `bench`, cask). No tocar el soporte de máquinas y hc. Cada recorte pesa contra el seguimiento de upstream.

### B6. Builds y releases
Releases en GitHub para Linux, macOS Apple Silicon y Windows (Zig para ghostty; firma y notarización en macOS).

### B7. bond usa la app nueva
`bond setup`, el instalador del orquestador y las pruebas `tests/ui` con el binario del fork.

### C. Corte
Último sync de `jmanuelcorral/*` a la organización, traspaso de issues, instaladores, npm y tap apuntando a la organización, y en `jmanuelcorral/*` un README de mudanza y el repo archivado (no borrado: las URLs de `install.sh` siguen vivas).

## Progreso

- 2026-12-04: A1 hecho (`bond-labs-hq`, plan Free, admin).
- 2026-12-04: A2 hecho. `bond-labs-hq/bond` (público, 1 rama, 43 tags), `bond-labs-hq/bond-orchestrator` (público, desde bond-app, 2 ramas, 39 tags) y `bond-labs-hq/bond-hub` (privado). Actions desactivadas y 0 ejecuciones; remoto `labs` en los clones locales de bond, bond-app y bond-hub.
- 2026-12-04: B1 hecho. `bond-labs-hq/bond-app` es fork público de `herdrdev/herdr-app` (con todas sus ramas y 17 tags), Actions desactivadas y rama `upstream` en `5878172` (= `master` de upstream). Sincronizar desde un clon local: `git fetch upstream && git push origin upstream/master:upstream`; o `gh repo sync bond-labs-hq/bond-app -b master` para `master`.
- 2026-12-04: modelo de ramas del fork: `main` creada desde `master` (`5878172`) y por defecto; rama `upstream` borrada. Traer upstream: `gh repo sync bond-labs-hq/bond-app -b master` y luego merge de `master` en `main`. Clon local en `~/gitrepos/bond-app-next` (sin submódulos todavía).
