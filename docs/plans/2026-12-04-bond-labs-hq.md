---
name: "2026-12-04-bond-labs-hq"
description: "Llevar bond, bond-app (como bond-orchestrator) y bond-hub a la organización bond-labs-hq como copias hasta el corte, con un bond-docs nuevo y un fork público e independiente de herdr-app como nuevo bond-app"
created_at: "2026-12-04T09:00:00Z"
has_completed_all_phases: false
last_implementation_at: "2026-12-04T18:00:00Z"
---

# Organización bond-labs-hq y nuevo bond-app

## Fuente y revisión

- Identificador del plan: `bond-labs-hq`.
- Fuente: conversación del 2026-12-04 («Crear una nueva organizacion […] donde pueda "mover" todo esto, y hacer un fork de herdr-app, quitarle todo lo que no necesite y que sea el nuevo bond-app»).
- Aprobación: «bond-orchestrator me parece bien. publico. de momento el upstream. el mover es "copiar" hasta que todo este montado […] Haria un bond-docs con la web nueva y la documentacion» y «bond-labs-hq creada» (usuario, 2026-12-04).
- Revisión: bond `main` 1.17.1; bond-app `main`; herdr-app `herdrdev/herdr-app` `master` (push del 2026-12-03, Apache-2.0).
- Cambio de rumbo (2026-12-04, tarde): «vamos a dejar de ser compatibles con upstream […] la idea es que el fork sirva de base» y «si, me encaja. Documenta todo esto para que no se pierda el contexto». Ver la sección «Independencia de upstream».
- Nombres: `bond-labs`, `bond-hq` y `bondlabs` estaban ocupados por organizaciones ajenas; se eligió `bond-labs-hq` (plan Free, el usuario es admin).

## Objetivo

Que bond viva en la organización `bond-labs-hq` sin romper a quien lo usa hoy: mientras se monta, los repos de `jmanuelcorral` siguen siendo los oficiales y la organización tiene copias. bond-app pasa a ser un fork público e independiente de herdr-app, base propia de Bond, con lo que bond necesita; el orquestador actual se llama `bond-orchestrator`. La web y la documentación nuevas viven en `bond-docs`.

## Alcance y exclusiones

- En: copias de `bond`, `bond-app` → `bond-orchestrator` y `bond-hub`; repo `bond-docs`; fork `bond-app` de herdr-app; CI y releases en la organización; corte final.
- Fuera hasta el corte: tocar los repos de `jmanuelcorral` (salvo el sync normal de trabajo), los paquetes npm `@jmanuelcorral/*`, el tap `jmanuelcorral/tap` y la web actual.
- Fuera: fork de herdr-core (se usa el de upstream, con versión fijada); los `bond-app-sandbox*`, `homebrew-tap` y `openteam` no se copian salvo decisión posterior.

## Decisiones

- La organización es `bond-labs-hq`.
- Mover es copiar: copia con historial (ramas y tags) y Actions desactivadas al copiar, para que los tags no disparen releases. Issues, PRs, releases y secretos no se copian; las issues abiertas se pasan en el corte con `gh issue transfer`.
- El bond-app actual (orquestador en Node) pasa a `bond-labs-hq/bond-orchestrator`.
- ~~`bond-labs-hq/bond-app` es un fork público de `herdrdev/herdr-app` que sigue a upstream (`master` espejo, trabajo en `main`).~~ Sustituida el 2026-12-04 por la siguiente.
- `bond-labs-hq/bond-app` es un **fork independiente**: sin merges de upstream, remoto `upstream` solo para cherry-pick de arreglos concretos, nombres internos libres, `main` única rama. herdr-core sigue siendo upstream **con versión fijada** (decisión `2026-12-04-bond-app-deja-de-seguir-a-upstream-fork-independiente-con-cherry-pick-opcional-y-version-de-hc-fijada`).
- El layout `bond`, los mods `bond-*` y sus temas viven en el fork; `bond` es el único layout (decisión `2026-12-04-bond-app-trae-de-serie-el-layout-bond-sus-mods-y-temas-y-es-el-unico-layout`).
- El comando del orquestador es `bond-orchestrator` (npm `@bond-labs-hq/bond-orchestrator`); `bond-app` es la app de escritorio. Dentro de los runs, `bond-app ask|answer|loop` conserva su nombre (decisión `2026-12-04-el-comando-del-orquestador-pasa-a-ser-bond-orchestrator-y-bond-app-es-la-app-de-escritorio`).
- Las pruebas de los mods (`tests/ui` del orquestador) viven en el fork (`tests/mods`).
- `bond-labs-hq/bond-docs` tiene la web nueva y la documentación (Pages de la organización); sustituye al `pages.yml` de bond tras el corte.

## Independencia de upstream (2026-12-04)

Por qué. Seguir a upstream exigía merges cada semana con conflictos crecientes. Datos del 2026-12-04: `herdrdev/herdr-app` hizo 457 commits en 30 días (297 `fix`, 69 `feat`) y sacó releases 0.1.15 → 0.1.20 en tres semanas; tocó 708 ficheros, 71 de ellos ya cambiados por el fork (10%). El renombrado de textos alcanzó 88 ficheros, así que casi cualquier arreglo de upstream en ellos chocaría. Además el fork va a ser la base de Bond, no una variante de Herdr.

Qué ahorra:
- Merges y conflictos con upstream.
- Las reglas de «nombres internos intactos» del inventario de abajo dejan de aplicar: se pueden renombrar `HERDR_APP_HOME` y demás `HERDR_*` (→ `BOND_*`), los temporales `.herdr-*`, el crate `herdr-shell`, el contexto de teclado «Herdr» y el módulo de los mods (`import … from "herdr"` → `"bond"`; solo lo importan los mods `bond-*`, que son nuestros).
- Código y pruebas de upstream que Bond no usa: mods genéricos (`spaces`, `sheet-*`, `tabs`, `agents`, `pane`, `workspace-*`, `terminals-*`…), welcome, fixtures `main`/`terminals` y sus pruebas, el código de telemetría y feedback por HTTP, scripts de notas y clips (`notes-*`), `bench` si no se usa.
- Rodeos: `CHANGELOG.bond.md` vuelve a `CHANGELOG.md`; `FORK.md` se simplifica; desaparece `master` como espejo.
- Opcional: sacar el repo de la red de forks de herdr en GitHub (hoy `gh pr create` en el fork apunta por defecto a herdrdev; hay que forzar `--repo bond-labs-hq/bond-app`). Sin decidir.

Qué no ahorra (pasa a ser nuestro):
- **herdr-core sigue siendo upstream.** La app habla con el core por un protocolo versionado (`GENERATION = 1` en `src/hc.rs`; `distribution/core-version` = 0.1.11 como mínimo) y hoy la app **actualiza el core sola** desde `releases.herdr.dev` (`src/update.rs`, `latest_core`). Un core de generación nueva rompería una app que ya no sigue a upstream. Hay que fijar la versión de hc en la app (sin actualización automática del core), en sus instaladores, en el orquestador (`MIN_HC_VERSION`, instalación) y en la imagen del runner, y subirla a mano tras probarla.
- Los arreglos de la app (unos 300 al mes en upstream) salvo los que traigamos con cherry-pick desde el remoto `upstream` (seguridad, plataforma, protocolo del core); cada vez costará más.
- `vendor/` (gpui, zed) y ghostty: mucho código Rust que mantenemos nosotros.

## Inventario B2/B3 (fork en `5878172`, revisado)

> Nota (2026-12-04): la regla de «nombres internos intactos» de este inventario se escribió para seguir a upstream y ya no aplica; ver «Independencia de upstream».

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

### A3. Las copias publican aparte — hecho (en PR), con CI activa
Revisar en las copias: URLs `jmanuelcorral/...` (instaladores, docs, `hub.toml`, `repository` de `package.json`, imagen del runner, trusted publishing de npm), renombrado `bond-app` → `bond-orchestrator` en el orquestador, y destino de publicación (scope npm de la organización o solo pre-releases). Activar Actions cuando la CI no pueda publicar en los canales actuales.

### A4. bond-docs
Repo nuevo con la web y la documentación (`docs/` de bond y la del orquestador). Pages en la organización.

### B1. Fork — hecho
Fork público de `herdrdev/herdr-app` en la organización con nombre `bond-app`; trabajo en `main` (por defecto). Clon local en `~/gitrepos/bond-app-next` (remotos `origin` y `upstream`). Desde la independencia de upstream, `master` sobra (se borra en B5) y `upstream` es solo para cherry-pick.

### B2. Rebranding mínimo — hecho (PR #1)
Nombre de binario, bundle, id de la app y carpetas de configuración; iconos y temas de bond; layout de bond por defecto. Conservar `LICENSE` y `THIRD-PARTY-NOTICES` y marcar los ficheros modificados (Apache-2.0); quitar la marca «Herdr» de la interfaz.

### B3. Sin dependencias de herdr.dev — hecho (PR #1)
Desactivar telemetría (`src/telemetry.rs`), feedback (`src/feedback.rs`) y el actualizador (`src/update.rs`) o apuntarlo a las releases propias; instaladores de `distribution/` sin `releases.herdr.dev`.

### B4. bond de serie — hecho (PR #2)
`app/layouts`, `mods`, `themes` y `brand` de bond-orchestrator pasan a `defaults/` del fork; `bond` único layout. Pendiente de valorar: que la app arranque y supervise el orquestador.

### B5. Recorte y renombrado interno (ampliada por la independencia de upstream)
Con una lista cerrada, revisada por el usuario antes de borrar:
- Quitar lo de upstream que Bond no usa: mods genéricos, welcome, fixtures `main`/`terminals` y sus pruebas (reescribiendo las pruebas del motor de layouts sobre `bond` o fixtures propios), telemetría y feedback por HTTP (código entero, no solo apagado), scripts de notas y clips, `bench`, cask; WSL solo si se decide no soportarlo.
- Renombrar nombres internos: `HERDR_*` → `BOND_*` (sin compatibilidad con los nombres viejos salvo que se decida), módulo de mods `"herdr"` → `"bond"` y `herdr.d.ts` → `bond.d.ts` (y `api/`), crate `herdr-shell`, contexto de teclado, temporales `.herdr-*`.
- `CHANGELOG.bond.md` → `CHANGELOG.md`; `FORK.md` reescrito como «origen y licencia» y cherry-pick; borrar la rama `master` del fork.
- Quitar el código y los scripts de firma heredados (decisión «Bond se distribuye sin firma de código»): `scripts/mac-sign`, `scripts/mac-dmg`, `scripts/mac-notary-test`, `distribution/macos/dmg`, fixtures de codesign y los pasos de firma de `scripts/package`; la comprobación de firma de releases de `src/update.rs` se ajusta a builds ad hoc.
- No tocar el soporte de máquinas y hc.

### B5b. Versión de hc fijada — hecho en local (0.1.22)
- App: sin actualización automática del core (`src/update.rs`: `latest_core`, `checks_core`, `update_to`); la versión de hc soportada se fija en el código (`distribution/core-version` y `hc::core_min`) y la app ofrece instalar exactamente esa.
- Instaladores de la app: instalan esa versión de hc, no la última.
- bond-orchestrator: `MIN_HC_VERSION` y su instalación de hc con la misma versión.
- Imagen del runner: hc fijado a esa versión (`runner/versions.env`).
- Subir hc es una tarea explícita: probar, cambiar la versión en los cuatro sitios y publicar.

### B6. Builds y releases — en PR (bond-app #5, bond-orchestrator #4)
Releases en GitHub para Linux, macOS Apple Silicon y Windows (Zig para ghostty; firma y notarización en macOS).

### B8. Bond arranca y vigila el orquestador (nueva)
Decisión «Bond arranca y vigila el orquestador». Al abrir, si la API local no responde, Bond arranca el orquestador; mientras está abierto comprueba su salud y lo reinicia si cae, con límite de reintentos, y enseña su estado (barra de estado y tablero). Diseño elegido por el usuario (2026-12-04, «A través del servicio, sigue vivo (Recomendado)»): Bond usa el servicio de usuario que instala el setup (systemd, launchd, tarea de Windows). Si la API no responde, lo arranca con `bond-orchestrator service start` (o lo instala si falta) y lo reinicia si cae. Al cerrar Bond el orquestador sigue en marcha, igual que las terminales en hc, y los runs siguen entregando y reconciliando.

### B7. bond usa la app nueva (hecho, en PR)
- bond-orchestrator (copia en la organización, clon `~/gitrepos/bond-orchestrator`, rama `b7-orchestrator`): comando `bond-orchestrator`, paquete `@bond-labs-hq/bond-orchestrator`, apunta a Bond (`bond-app`, `~/.config/bond-app`, releases de Bond), deja de instalar layout/mods/temas y borra `app/`; limpieza de lo que versiones antiguas instalaron en `~/.config/herdr-app`.
- bond-app (fork): pruebas de los mods en `tests/mods` (rama `b7-mod-tests`).
- bond (copia en la organización, clon `~/gitrepos/labs-bond`, rama `b7-orchestrator-command`): `bond app` usa `bond-orchestrator open|start`, sin paso de instalación ni `--token-file`.

### C. Corte
Antes: fusionar la pila del fork y sacar `bond-labs-hq/bond-app` de la red de forks (Settings → Danger Zone → Leave fork network; permanente; decisión «bond-app sale de la red de forks…»).
Último sync de `jmanuelcorral/*` a la organización, traspaso de issues, instaladores, npm y tap apuntando a la organización, y en `jmanuelcorral/*` un README de mudanza y el repo archivado (no borrado: las URLs de `install.sh` siguen vivas).

## Progreso

- 2026-12-04: A1 hecho (`bond-labs-hq`, plan Free, admin).
- 2026-12-04: A2 hecho. `bond-labs-hq/bond` (público, 1 rama, 43 tags), `bond-labs-hq/bond-orchestrator` (público, desde bond-app, 2 ramas, 39 tags) y `bond-labs-hq/bond-hub` (privado). Actions desactivadas y 0 ejecuciones; remoto `labs` en los clones locales de bond, bond-app y bond-hub.
- 2026-12-04: B1 hecho. `bond-labs-hq/bond-app` es fork público de `herdrdev/herdr-app` (con todas sus ramas y 17 tags), Actions desactivadas y rama `upstream` en `5878172` (= `master` de upstream). Sincronizar desde un clon local: `git fetch upstream && git push origin upstream/master:upstream`; o `gh repo sync bond-labs-hq/bond-app -b master` para `master`.
- 2026-12-04: modelo de ramas del fork: `main` creada desde `master` (`5878172`) y por defecto; rama `upstream` borrada. Traer upstream: `gh repo sync bond-labs-hq/bond-app -b master` y luego merge de `master` en `main`. Clon local en `~/gitrepos/bond-app-next` (sin submódulos todavía).
- 2026-12-04: B2 y B3 hechos en `bond-app` rama `b2-identity` (`0f5bcc2`, sin push): nombres en `src/brand.rs`, iconos de bond, `~/.config/bond-app`, documento del core `bond-app`, telemetría sin endpoint, feedback por issue de GitHub, actualizador de la app desde las releases de GitHub y del core desde herdr.dev, notas en `CHANGELOG.bond.md`, `win98` fuera, avisos y docs regenerados, README y `FORK.md`. Pruebas: Rust todas en verde (697 app, 743 herdr-shell e integración); bun 247/248 (`spaces.test.ts` falla igual en `master` de upstream en esta máquina); `docs-check` en verde. Pendiente: instaladores de `distribution/` y workflows de release (B6), layout y mods de bond de serie (B4). Herramientas: Zig 0.16.0 en `~/.local/opt`, cargo-about 0.9.3. Ojo: un build de depuración completo ocupa ~30 GB; usar `CARGO_PROFILE_DEV_DEBUG=0 CARGO_INCREMENTAL=0` (~3 GB).
- 2026-12-04: B4 hecho en `bond-app` rama `b4-bond-defaults` (`907527a`, encima de `b2-identity`): layout `bond`, 7 mods `bond-*` y temas en `defaults/`; `bond` único layout, de arranque y de reserva; `main`/`terminals` a `tests/fixtures/layouts`; los mods llaman a `bond-orchestrator`. Los 7 mods pasan `bond-app check`; Rust todo en verde; bun 247/248 (la misma de upstream); docs-check en verde. Pendiente B7: el orquestador deja de instalar mods, su comando pasa a `bond-orchestrator`, y sus pruebas `tests/ui` de los mods se traen o apuntan al fork.
- 2026-12-04: B7 en curso. Fork: pruebas de los mods en `tests/mods` (`450f32e`, rama `b7-mod-tests`, 139/139 en verde con `bun run test:mods`, incluidas en `just test`; las aserciones que leen código del orquestador se quedan allí). bond: `bond app` con `bond-orchestrator` (`968bd50`, rama `b7-orchestrator-command`, 837 pruebas en verde). Orquestador: en marcha en `~/gitrepos/bond-orchestrator` rama `b7-orchestrator`. Nada de esto tiene push.
- 2026-12-04: decisión de independencia de upstream registrada; sustituye a «fork que sigue a upstream» y a «master copia exacta de upstream». B5 ampliada y B5b (hc fijado) añadida.
- 2026-12-04: B7 terminado en local, sin push:
  - bond-orchestrator, rama `b7-orchestrator` (`ab4c44f`, `87b3128`, `78a29ed`, `7e21602`, `e75167d`): comando y paquete `bond-orchestrator` / `@bond-labs-hq/bond-orchestrator`; servicios `bond-orchestrator.service`, launchd `io.github.bond-labs-hq.orchestrator`, tarea de Windows `bond-orchestrator`, retirando el servicio `bond-app` antiguo; instala Bond ≥ 0.1.20 desde el manifiesto de GitHub; `open` solo abre Bond; `install` solo avisa de que Bond trae la interfaz; fuera `app/`, `scripts/app-install.ts`, lanzador, `--api` y `--token-file`; limpieza de lo instalado en `~/.config/herdr-app` por versiones antiguas (`src/core/legacy-ui.ts`, solo lo marcado). `typecheck` limpio, unit 650/650, integración 31 bien y 2 fallos de `reconciliation.test.ts` que ya fallaban en `5e9c420`.
  - Ojo, comportamiento nuevo: `setup` y `update` **desinstalan el paquete npm `@jmanuelcorral/bond-app`**, porque su comando `bond-app` tapa al de Bond en el PATH. Revisarlo antes del corte; en esta máquina está instalado (0.3.30).
  - Pendiente: en macOS el setup no re-firma ad hoc `Bond.app` como hace `distribution/install.sh` con builds sin firmar; `package.json` sigue en 0.3.30 (entrada en «Sin publicar»).
  - Fork `bond-app`, rama `b7-mod-tests`: `450f32e` (tests/ui) y `a3c7670` (bloques de modelos de mods que estaban en tests/unit del orquestador: board-models, pi-models-builder). 161/161 con `bun run test:mods`.
  - bond, rama `b7-orchestrator-command` (`968bd50`).
- 2026-12-04: B5b hecho en local, sin push. Versión fijada: herdr-core **0.1.22** (la instalada en la máquina de desarrollo y con la que pasaron las pruebas de integración del orquestador; la 0.1.23 salió el mismo día y no se ha probado).
  - Fork `bond-app`, rama `b5b-pin-core` (encima de `b7-mod-tests`): `brand::CORE_VERSION`; la app ya no lee `core/latest.json`, solo ofrece la fijada si la conectada es más vieja; `hc update --version <fijada>` (suelo, nunca baja); Setup e instaladores pasan `HC_VERSION` (también en WSL); prueba que mantiene `distribution/install.{sh,ps1}` al día. Rust 698 + 743 en verde, mods 161/161, docs-check en verde.
  - bond-orchestrator, rama `b5b-pin-hc` (encima de `b7-orchestrator`): `HC_VERSION = '0.1.22'` en `src/runner/hc-client.ts` (`MIN_HC_VERSION` sigue en 0.1.17); setup instala desde `core/0.1.22/manifest.json`; pistas de doctor con la versión fijada; `runner/Dockerfile` de hc 0.1.17 a 0.1.22 con los checksums del manifiesto oficial; prueba `tests/unit/hc-pin.test.ts`. Unit 653/653.
  - Sin verificar: la imagen del runner con hc 0.1.22 no se ha reconstruido (comparte etiqueta con los runs vivos y el disco está al 99%); hay que reconstruirla y pasar los e2e antes del corte.
  - bond no instala hc por su cuenta: nada que fijar ahí.
  - Subir hc en el futuro: cambiar `brand::CORE_VERSION` y los instaladores de Bond, `HC_VERSION` y el Dockerfile (con checksums) del orquestador, probar y publicar.
- 2026-12-04: A3 + CI.
  - Decisión nueva: todo se instala con npm/npx; bond es `@bond-labs-hq/bond`; sin binarios de bond, instaladores curl, Homebrew ni AUR; la imagen del runner instala bond con npm a versión fijada (sustituye a D-H). Las actualizaciones internas (`bond update`, `bond-orchestrator update`, avisos de versión nueva) leen npm; Bond (app de escritorio) sigue con sus releases de GitHub.
  - bond, rama `a3-npm-only` (PR bond-labs-hq/bond#2, sobre #1): paquete `@bond-labs-hq/bond`, fuera binarios, `install.{sh,ps1}`, `packaging/`, `brew.yml`; `bond update` por npm; CI construye y prueba el paquete npm en los tres sistemas; decisión propia `2026-12-04-bond-se-publica-como-bond-labs-hq-bond-y-solo-se-instala-con-npm-npx` sustituye a la de `@jmanuelcorral/bond`. `bun test` 839/839.
  - bond-orchestrator, rama `a3-org` (PR bond-labs-hq/bond-orchestrator#3, sobre #2): setup/update instalan bond con npm y retiran `@jmanuelcorral/bond` global (un bond de Homebrew o binario no se borra: se avisa); avisos de versión y doctor contra npm; imagen del runner con `@bond-labs-hq/bond@<BOND_VERSION>`; URLs a la organización; decisión propuesta `2026-12-04-migracion-de-bond-a-bond-labs-hq-bond-en-setup-y-update`. `npm test` 655/655.
  - Fork `bond-app`: la CI de upstream compilaba `-p herdr-app` y miraba `master`; arreglado en `b2-identity` (PR #1) y propagado con merges; `release.yml` de upstream (firma de herdr) borrado; pruebas de mods en CI desde `b7-mod-tests` (Node 24).
  - Actions activado en bond-app, bond-orchestrator y bond; desactivados `release` (los tres que lo tienen), `brew` y `pages` de bond. bond-hub sin workflows. Sin secretos en la organización: ningún workflow puede publicar.
  - Bloqueos antes de publicar: crear el scope `@bond-labs-hq` en npmjs con trusted publishing (bond y bond-orchestrator); hasta entonces setup, update y la imagen del runner no pueden instalar bond.
  - Pendiente: `hub.toml` de bond-hub sigue apuntando a `jmanuelcorral` (se cambia en el corte); bond tiene deriva previa en 4 skills de `.agents/skills` (`bond sync --check`).
- 2026-12-04: CI en verde en las tres pilas de PR. bond-app #1–#4 y bond-orchestrator #1–#3 en verde (Linux, macOS, Windows). bond #1 y #2 fallaban en 9 pruebas que ya fallaban en `jmanuelcorral/bond` `main` desde el 27-11 (setup sin agente instalado, commits sin identidad de git) y 8 más solo en Windows (simuladores en shell POSIX); bond #3 (`ci-green`, sobre #2) lo arregla: `pi` falso en el PATH, identidad propia en los commits de prueba, esos simuladores saltados en Windows como ya lo estaban los de npm, y `bond sync` de 4 skills con deriva. Las #1 y #2 quedan en verde al fusionar la pila.
- 2026-12-04: B6. Decisiones del usuario: primera versión de Bond **1.0.0** («1.0.0»; los tags heredados de herdr v0.1.x se quedan y no chocan) y **sin firma por ahora** («Sin firma por ahora (Recomendado)»: macOS ad hoc, Windows sin firmar).
  - Fork `bond-app`, rama `b6-releases` (PR #5, sobre #4): `release.yml` nuevo; construye linux-x86_64, linux-aarch64, macos-aarch64 y windows-x86_64 con `scripts/package`; un tag `v*` publica una release de GitHub con `bond-app-<target>.tar.gz`, `latest.json` (URLs `releases/download/v<versión>/…`; lo leen el actualizador, los instaladores y el setup del orquestador desde `releases/latest/download/latest.json`), `changelog.md` (de `CHANGELOG.bond.md`) e instaladores; las PR que tocan empaquetado construyen las cuatro plataformas sin publicar. `distribution/install.{sh,ps1}` leen el manifiesto de GitHub. Cargo 1.0.0. Pruebas locales en verde; los builds reales los comprueba la PR.
  - bond-orchestrator, rama `b6-bond-1-0` (PR #4, sobre #3): `MIN_BOND_APP_VERSION` 1.0.0. 655/655.
  - Para publicar Bond 1.0.0: fusionar la pila del fork en `main` y empujar el tag `v1.0.0` desde `main`.
  - Sin firma, de forma definitiva (decisión «Bond se distribuye sin firma de código»).
- 2026-12-04: decisiones del usuario: salir de la red de forks (después de fusionar las PR del fork), Bond arranca y vigila el orquestador (fase B8 nueva) y no habrá firma de código (el código de firma heredado se quita en B5).
