---
name: "2026-12-07-bond-bienvenida-temas-idioma"
description: "Bond: bienvenida sin el paso de AGENTS.md, icono de robot para Agentes, tema y tamaño de letra en la bienvenida con la apariencia que sigue al tema, e idioma elegible (español/inglés) con toda la interfaz traducida"
created_at: "2026-12-07T10:30:00Z"
has_completed_all_phases: true
last_implementation_at: "2026-12-07T15:00:00Z"
---

# Bond: bienvenida, temas e idioma

## Fuente y revisión

- Identificador del plan: `bond-bienvenida-temas-idioma`.
- Fuente: conversación del 2026-12-07, tras probar Bond 1.0.2 («quitaria el ultimo paso (no quiero que la gente cambie el AGENTS.md) […] me gusta mas el del robot […] En el paso del appearance, seleccionaria el tema, y el tamaño de letra […] si seleccionas un tema oscuro, por defecto sea siempre oscuro […] creo que super importante que trabajemos en las traducciones […] Podemos seleccionar el idioma en el welcome?»).
- Revisión: `bond-labs-hq/bond-app` `main` en 1.0.2 (bienvenida de Bond, #10; scroll en diálogos, #11).
- Aprobación: decisiones del usuario el 2026-12-07 (ver «Decisiones»); «si, empieza por la fase 1» y «quiero que la siguiente version tenga todo lo que te he pedido».
- **Hecho (2026-12-07):** las cinco fases salen juntas en **Bond 1.1.0** (bond-app #13 y #14) y **bond-orchestrator 0.5.0** (#8). Pendiente conocido: el menú «Window» de macOS en inglés (gpui lo reconoce por su nombre), placeholders que cambian de idioma al reabrir, títulos de `mod.json` en inglés.

## Objetivo

Que la primera experiencia de Bond sea coherente: una bienvenida de tres páginas sin invitar a tocar `AGENTS.md`, donde se eligen idioma, tema y tamaño de letra y se construye la imagen; un tema que decide solo si Bond se ve claro u oscuro; y una interfaz entera en el idioma elegido, sin la mezcla actual de español e inglés.

## Estado actual (verificado en el código)

- **Bienvenida** (`defaults/frame/welcome/main.js`): 4 páginas. La 4.ª («Make it yours») propone dar al agente `ASK` («Read ~/.config/bond-app/AGENTS.md…»), además del atajo de la paleta, `hc` y feedback.
- **Icono de Agentes**: el botón de la barra de título (`bond-titlebar/main.js:535`, `panelButton(…, "agents")`) usa `bond-titlebar/agents.svg`, un rectángulo con una barra (parece un sidebar). La bienvenida usa `frame/welcome/bot.svg` (lucide `bot`, el robot).
- **Temas**: `settings.json` guarda `appearance` (`light`/`dark`, sin él = sistema) y `zoom`. El tema lo fija el **layout** (`bond.json`: `"theme": {"light": "bond-light", "dark": "bond-dark"}`), que manda sobre el de la persona (`Settings::compose`: `look.theme.or(person.theme)`). `app.theme` cambia **solo la mitad** de su claridad (un tema oscuro sustituye la mitad oscura). Por eso, con apariencia «Sistema» y el sistema en claro, elegir Dracula no se ve: sigue `bond-light`. El selector «Tema» de la barra (`bond-titlebar`) tiene «Modo» (Sistema/Claro/Oscuro) aparte y temas descargables de terminalcolors.com.
- **Tamaño**: la bienvenida ofrece «Size» = `zoom` (todo Bond). Aparte existe `font_size` (la letra de los terminales).
- **Idiomas**: no hay i18n. Inglés en Rust (≈80 comandos de la paleta, menús, avisos) y en los mods del marco (≈300 textos: welcome, settings, palette, whatsnew, feedback) y en los mods genéricos de herdr; español en los mods `bond-*` (≈1.450 textos: board 665, settings 387, agents 253, status 58, titlebar 55, tabs 17, pane 11). Parte de lo que se ve viene del orquestador (errores y progreso de la API, p. ej. «Preparando el build…»), en español.

## Alcance y exclusiones

- En: bienvenida, icono de Agentes, regla tema→apariencia (bienvenida y barra), infraestructura de idioma, traducción completa de Bond a español e inglés, selector de idioma en la bienvenida y en Ajustes.
- En, fase aparte: mensajes que vienen del orquestador.
- Fuera: más idiomas que español e inglés (la infraestructura los admite, pero no se traducen ahora); traducir la documentación y la web (`bond-docs`); traducir la salida de `hc`, `bond` o `bond-orchestrator` en terminal.

## Diseño

### Bienvenida (3 páginas)

1. **Qué es Bond** — arriba, el **idioma** (Español / English); se aplica al momento, también a la propia bienvenida.
2. **Prepara tu entorno** — agentes e imagen (como en 1.0.2).
3. **Tu Bond** — **tema** (los instalados con su muestra de color, «Bond» es el par claro/oscuro, y la rejilla de terminalcolors.com, que se descarga al elegir) y **tamaño** (zoom); debajo, «tus agentes siguen trabajando» (herdr-core) en una línea, y el atajo de la paleta.

Se quitan la página «Make it yours», la línea de `AGENTS.md` y la mención a otros layouts. El atajo de la paleta pasa a la página 3; feedback queda en Ajustes.

### Tema → apariencia

Al elegir un tema (en la bienvenida o en «Tema» de la barra):

| Tema elegido | Qué se guarda | Resultado |
|---|---|---|
| Solo oscuro (Dracula, Nord…) | `app.theme` + `appearance: "dark"` | Siempre oscuro, aunque el sistema esté en claro |
| Solo claro (Catppuccin Latte…) | `app.theme` + `appearance: "light"` | Siempre claro |
| Con las dos versiones (Bond) | el par + sin `appearance` | Sigue al sistema |

La claridad de un tema se mide como ya hace `isLightTheme` (luminancia del fondo). El «Modo» manual de la barra sigue existiendo para quien quiera forzarlo después.

### Idioma

- **Ajuste**: `settings.json` → `"language": "es" | "en"`; sin él, el idioma del sistema (español si el sistema está en español; si no, inglés).
- **Catálogo único** en la app: `defaults/i18n/es.json` y `en.json`, claves por mod (`bond-board.launch.title`…), con `{variables}` y plurales simples. Lo carga Rust y lo usan Rust (comandos, menús, avisos) y los mods.
- **API para mods**: `t(key, vars?)` y `language()` en el módulo `herdr` (nuevo en `herdr.d.ts`, con su test de API), y el cambio de idioma vuelve a pintar todo como un cambio de tema. Un solo catálogo evita copiar un `i18n.js` en cada mod (los mods no pueden importar de la carpeta de otro).
- **Orquestador**: los mods mandan `Accept-Language`; el orquestador devuelve sus mensajes de UI en ese idioma (catálogo propio en `bond-orchestrator`). Fase aparte.
- **Tests**: uno que falla si una clave usada no existe en los dos idiomas o si queda texto visible sin pasar por `t()` en los mods `bond-*` y del marco (lista de excepciones explícita).

## Fases

Cada fase es una PR de `bond-labs-hq/bond-app` (salvo la 5) y puede salir en su propia versión.

1. **F1 — Bienvenida, icono y temas** (pequeña, 1.0.3)
   - Quitar la página 4; mover el atajo de la paleta a la página 3.
   - Robot (`bot.svg`) en el botón Agentes de la barra.
   - Página 3: selector de tema + tamaño de letra; regla tema→apariencia en la bienvenida y en «Tema» de la barra (`useTheme`).
   - Verificación: tests de render de las páginas; test de la regla con un tema claro, uno oscuro y el par; prueba en el Mac.
2. **F2 — Infraestructura de idioma** (sin cambios visibles)
   - `language` en ajustes, detección del idioma del sistema, carga de `defaults/i18n/*.json`, `t()`/`language()` para mods y Rust, repintado al cambiar.
   - Verificación: tests de Rust de carga y de reserva (clave sin traducir → inglés → la clave); test de API de `herdr.d.ts`.
3. **F3 — Marco y Rust** (inglés → catálogo, traducción al español)
   - Comandos de la paleta, menús, avisos, welcome, settings, palette, whatsnew, feedback y los mods genéricos que trae Bond.
   - Selector de idioma en la página 1 de la bienvenida y en Ajustes.
4. **F4 — Mods `bond-*`** (español → catálogo, traducción al inglés)
   - board, settings, agents, status, titlebar, tabs, pane: ≈1.450 textos; por mod, una PR o una por grupo.
   - Verificación: el test de «sin texto suelto»; las pruebas de `tests/mods` en los dos idiomas.
5. **F5 — Orquestador** (`bond-labs-hq/bond-orchestrator`)
   - `Accept-Language` en las peticiones de los mods; mensajes de error y progreso de la API traducidos.

Orden: F1 se puede hacer ya y no depende de nada; F2 antes de F3–F5; F3 y F4 pueden ir en paralelo cuando exista F2.

## Riesgos

- **Volumen de F4**: ≈1.450 textos con contexto (estados, plurales, mensajes con variables). Mitigación: extraer por mod, revisar las traducciones por pantallas y no por ficheros.
- **Textos construidos por concatenación** (`` `Lanzar «${title}»` ``): hay que pasarlos a claves con variables, no traducir trozos.
- **Tests que buscan texto literal** (`tests/mods`, `render_tests.rs`): habrá que fijar el idioma en los tests o buscar por clave.
- **Temas descargados**: un tema de terminalcolors.com sin variante decide su apariencia por su fondo; un fondo intermedio puede caer en el lado equivocado (umbral de luminancia ajustable).

## Decisiones

- **Tamaño de letra** = el `zoom` de toda la app (usuario: «Todo Bond (zoom)»).
- **Temas en la bienvenida**: los instalados **y** la rejilla de terminalcolors.com, que se descargan al elegirlos (usuario: «También la rejilla para descargar»). Sin red, solo los instalados.
- **Idioma por defecto**: el del sistema (usuario: «El del sistema»).
- **Orquestador**: entra como F5 (usuario: «Sí, como fase 5»).
- Registradas en `docs/decisions/`: `2026-12-07-el-tema-decide-la-apariencia-…`, `2026-12-07-bond-se-traduce-a-espanol-e-ingles-…`, `2026-12-07-la-bienvenida-de-bond-tiene-tres-paginas-…`.
