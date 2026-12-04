---
id: "2026-12-04-bond-app-trae-de-serie-el-layout-bond-sus-mods-y-temas-y-es-el-unico-layout"
title: "bond-app trae de serie el layout bond, sus mods y temas, y es el único layout"
status: "accepted"
date: "2026-12-04"
decided_by: "user"
accepted_by: "usuario, 2026-12-04, en respuesta a las preguntas de B4: «Mover al fork (Recomendado)» y «Solo bond»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-12-04-bond-labs-hq.md"
  - "branch: main"
  - "head: c73872b"
---


## Context

El layout bond, los mods bond-* y los temas vivían en el orquestador (app/) y npm run app:install los copiaba a la carpeta de herdr-app reescribiendo su config.js.

## Decision

El layout bond, los 7 mods bond-* (con las imágenes de marca en bond-titlebar) y los temas bond-light/bond-dark viven en defaults/ de bond-labs-hq/bond-app y se instalan con la app. bond es el único layout instalado, el de arranque y el de reserva; main y terminals de upstream quedan como datos de prueba en tests/fixtures/layouts. Los mods usan por defecto la API 127.0.0.1:6969 y el token ~/.bond-app/token. En B7 el orquestador deja de instalarlos.

## Rejected alternatives

Dejar los mods en el orquestador (descartado: app y mods versionados por separado). Mantener main y terminals (descartado por el usuario: solo bond).
