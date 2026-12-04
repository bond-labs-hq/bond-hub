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

## Inventario B2/B3 (fork en `5878172`, revisado)

Huella: «herdr» aparece unas 2.300 veces en 264 ficheros; la mayoría en `vendor/` (gpui, zed: no se toca), `crates/herdr-shell`, `defaults/mods` y la API `defaults/herdr.d.ts`. Regla: se cambia lo que ve la persona y lo que choca con un herdr-app instalado; los nombres internos (crates, `herdr.d.ts`, variables `HERDR_*`) se quedan para que el merge de upstream siga siendo barato.

Revisión del usuario (2026-12-04): «1. io.github 2. abrir una issue en github 3. Notas de bond 4. quitalo ya».

### Identidad (B2)

| Qué | Hoy | Dónde | Propuesta |
|---|---|---|---|
| Paquete y binario | `herdr-app` | `Cargo.toml:12`, `scripts/package`, `justfile` | `bond-app` |
| Bundle macOS | `Herdr.app`, `dev.herdr.app`, icono `Herdr` | `scripts/package:83-90`, `scripts/install-macos:20-27`, `src/update.rs:48`, `src/core_bin/cli_link.rs` | `Bond.app`, `io.github.bond-labs-hq.app` |
| App id (Wayland/X11) | `herdr-app` | `src/main.rs:279`, `src/setup.rs:81`, `StartupWMClass` en `distribution/install.sh:101` y `scripts/install-linux:23` | `bond-app` |
| Carpeta de configuración | `~/.config/herdr-app` (`HERDR_APP_HOME`) | `src/mods.rs:68` | `~/.config/bond-app`; la variable se queda |
| Socket de control | `<config>/herdr-app.sock` | `src/control.rs:16` | sale de la carpeta; renombrar a `bond-app.sock` |
| Enlace CLI | `~/.local/bin/herdr-app` | `src/core_bin/cli_link.rs:20` | `~/.local/bin/bond-app` |
| Documento en el core | `doc "herdr-app"` | `src/mirror_sync.rs:77,95` | `bond-app`: si no, bond-app y herdr-app sobre el mismo core comparten espacios y pestañas |
| Iconos | `assets/icons/Herdr.icns`, `herdr-app.ico`, `herdr-ui-icon-clean.{png,svg}` | `assets/icons` | logo de bond (`bond-orchestrator/app/brand`) |
| Textos con «Herdr» | ~70 en `src` (comandos, avisos, `keys.rs`), `defaults/frame` (welcome 8, settings 7, palette 2), mods `menu`, `sheet-side`, `workspace-chrome` | | «Bond» en lo visible; descripciones de `src/commands.rs` también (las lee la paleta y `do`) |
| Layouts y temas de serie | `main` (Herdr), `terminals`, `win98`; temas `atom-one-dark`, `win98` | `defaults/layouts`, `defaults/themes` | `bond` por defecto con `bond-light`/`bond-dark`; `win98` (layout, tema y mod) fuera ya en B2 |

Se mantiene a propósito: la verificación de firma de herdr-core (`dev.herdr.core`, `src/core_bin.rs:325`), su instalación y actualización desde `releases.herdr.dev/core` (`src/core_bin.rs:238,330`, `src/setup.rs:23,27`, `src/update.rs:222`) y las rutas `herdr-core` del core: se usa el core de upstream.

### Conexiones con herdr.dev (B3)

Hoy telemetría, feedback y actualizador solo se activan en builds con `HERDR_APP_RELEASE` (lo pone `scripts/package:57`). Las releases de bond necesitan esa bandera para el actualizador, así que hay que separar las tres cosas:

- Telemetría (`src/telemetry.rs`, `telemetry.herdr.dev/v1/report`): apagada siempre (sin endpoint por defecto); se quitan el ajuste y el consentimiento de la interfaz.
- Feedback (`src/feedback.rs`, `telemetry.herdr.dev/v1/feedback`; `defaults/frame/feedback`): abre una issue en `bond-labs-hq/bond-app` en vez de enviar.
- Actualizador de la app (`src/update.rs`, `releases()` = `releases.herdr.dev`): dos orígenes, la app desde las releases de bond y el core desde `releases.herdr.dev/core`. Hoy comparten `HERDR_RELEASES_URL`.
- Notas de versión (`src/update_notes.rs`, `defaults/frame/whatsnew`, `media.herdr.dev`): las de bond (CHANGELOG del fork).
- Instaladores (`distribution/install.{sh,ps1}`, `src/setup.rs:20,22`): los de bond; siguen instalando herdr-core de upstream.
- Enlaces a `herdr.dev` y `herdr.dev/layouts` en la interfaz: a `bond-docs`.
- CI (`.github/workflows/ci.yml`, `release.yml`): revisar antes de activar Actions.

### Efecto en bond-orchestrator y bond

El orquestador nombra `herdr-app` en 45 ficheros: instala herdr-app desde `releases.herdr.dev/app/latest.json` (`src/core/setup-install.ts:42`), copia layout y mods a `~/.config/herdr-app` (`HERDR_APP_HOME`), llama a `herdr-app do|commands|check` y las pruebas `tests/ui` usan `herdr-app check --print-spec`. bond (`lib`) nombra `herdr-app` en `config` y el setup. Todo esto cambia en B7, no antes: hasta el corte siguen usando herdr-app.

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
- 2026-12-04: B2 y B3 hechos en `bond-app` rama `b2-identity` (`0f5bcc2`, sin push): nombres en `src/brand.rs`, iconos de bond, `~/.config/bond-app`, documento del core `bond-app`, telemetría sin endpoint, feedback por issue de GitHub, actualizador de la app desde las releases de GitHub y del core desde herdr.dev, notas en `CHANGELOG.bond.md`, `win98` fuera, avisos y docs regenerados, README y `FORK.md`. Pruebas: Rust todas en verde (697 app, 743 herdr-shell e integración); bun 247/248 (`spaces.test.ts` falla igual en `master` de upstream en esta máquina); `docs-check` en verde. Pendiente: instaladores de `distribution/` y workflows de release (B6), layout y mods de bond de serie (B4). Herramientas: Zig 0.16.0 en `~/.local/opt`, cargo-about 0.9.3. Ojo: un build de depuración completo ocupa ~30 GB; usar `CARGO_PROFILE_DEV_DEBUG=0 CARGO_INCREMENTAL=0` (~3 GB).
- 2026-12-04: B4 hecho en `bond-app` rama `b4-bond-defaults` (`907527a`, encima de `b2-identity`): layout `bond`, 7 mods `bond-*` y temas en `defaults/`; `bond` único layout, de arranque y de reserva; `main`/`terminals` a `tests/fixtures/layouts`; los mods llaman a `bond-orchestrator`. Los 7 mods pasan `bond-app check`; Rust todo en verde; bun 247/248 (la misma de upstream); docs-check en verde. Pendiente B7: el orquestador deja de instalar mods, su comando pasa a `bond-orchestrator`, y sus pruebas `tests/ui` de los mods se traen o apuntan al fork.
