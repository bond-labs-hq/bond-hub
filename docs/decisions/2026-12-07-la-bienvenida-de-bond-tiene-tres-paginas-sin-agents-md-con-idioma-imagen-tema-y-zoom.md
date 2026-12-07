---
id: "2026-12-07-la-bienvenida-de-bond-tiene-tres-paginas-sin-agents-md-con-idioma-imagen-tema-y-zoom"
title: "La bienvenida de Bond tiene tres páginas, sin AGENTS.md: idioma, imagen, tema y zoom"
status: "accepted"
date: "2026-12-07"
decided_by: "user"
accepted_by: "usuario, 2026-12-07: «quitaria el ultimo paso (no quiero que la gente cambie el AGENTS.md) […] En el paso del appearance, seleccionaria el tema, y el tamaño de letra»; tamaño «Todo Bond (zoom) (Recommended)»; temas «También la rejilla para descargar»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-07-bond-bienvenida-temas-idioma.md"
  - "branch: main"
---


## Context

La bienvenida de Bond 1.0.2 tiene cuatro páginas; la última invita a pedir al agente que lea ~/.config/bond-app/AGENTS.md para cambiar Bond. La de apariencia solo ofrece Sistema/Claro/Oscuro y el zoom.

## Decision

La bienvenida tiene tres páginas: qué es Bond (con el idioma arriba), prepara tu entorno (agentes e imagen) y tu Bond (tema y tamaño, más el atajo de la paleta). Se quita la página «Make it yours» con la línea de AGENTS.md. El tamaño es el zoom de toda la app. El tema se elige entre los instalados y la rejilla de terminalcolors.com, que se descargan al elegirlos. El botón Agentes de la barra usa el icono del robot (lucide bot).

## Rejected alternatives

Tamaño solo para la letra de los terminales o dos controles (descartado: el zoom). Solo temas instalados (descartado: también la rejilla).

## Consequences

La página 3 necesita red para los temas de la rejilla; sin red, solo se ofrecen los instalados.
