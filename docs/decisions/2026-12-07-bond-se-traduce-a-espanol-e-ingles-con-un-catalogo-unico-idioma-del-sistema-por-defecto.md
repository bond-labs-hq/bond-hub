---
id: "2026-12-07-bond-se-traduce-a-espanol-e-ingles-con-un-catalogo-unico-idioma-del-sistema-por-defecto"
title: "Bond se traduce a español e inglés con un catálogo único; idioma del sistema por defecto"
status: "accepted"
date: "2026-12-07"
decided_by: "user"
accepted_by: "usuario, 2026-12-07: «creo que super importante que trabajemos en las traducciones. Ahora mismo hay una mezcla de español e ingles. Podemos seleccionar el idioma en el welcome?»; idioma por defecto «El del sistema (Recommended)»; orquestador «Sí, como fase 5 (Recommended)»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-07-bond-bienvenida-temas-idioma.md"
  - "branch: main"
---


## Context

La interfaz de Bond mezcla inglés (Rust y los mods del marco heredados de herdr, ≈380 textos) y español (los mods bond-*, ≈1.450 textos, y los mensajes del orquestador). No hay i18n.

## Decision

Bond se ofrece en español e inglés. El idioma es un ajuste (settings.json "language": "es" | "en"); sin él, el del sistema (español si el sistema está en español; si no, inglés). Los textos viven en un catálogo único de la app (defaults/i18n/es.json y en.json, claves por mod, con variables) que usan Rust y los mods mediante t() y language() del módulo herdr; cambiar de idioma vuelve a pintar todo. El idioma se elige en la primera página de la bienvenida y en Ajustes. El orquestador devuelve sus mensajes de interfaz en el idioma que le piden los mods (Accept-Language).

## Rejected alternatives

Un i18n.js copiado en cada mod (descartado: los mods no pueden importar de otra carpeta y habría catálogos duplicados). Español por defecto siempre (descartado: el del sistema). Dejar el orquestador fuera (descartado: seguirían saliendo mensajes en español en la interfaz en inglés).

## Consequences

Hay que pasar a claves los textos construidos por concatenación y fijar el idioma en los tests que buscan texto literal. Más idiomas quedan abiertos pero no se traducen ahora.
