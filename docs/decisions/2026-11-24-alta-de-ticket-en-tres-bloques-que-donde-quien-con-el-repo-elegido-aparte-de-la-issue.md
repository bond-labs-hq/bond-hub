---
id: "2026-11-24-alta-de-ticket-en-tres-bloques-que-donde-quien-con-el-repo-elegido-aparte-de-la-issue"
title: "Alta de ticket en tres bloques (Qué, Dónde, Quién) con el repo elegido aparte de la issue"
status: "accepted"
date: "2026-11-24"
decided_by: "agent:claude/dev-claude-2"
accepted_by: "«1. Sí, porque no tiene por qué coincidir el repo con la issue (hay repos de issues solo) 2. Las 2. 3. Haz un prototipo» y «me gusta, vamos con la implementación» (usuario, 2026-11-24)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: bond-app-azure-jira"
  - "branch: main"
  - "head: b3b2da1"
---


## Context

El diálogo de nuevo ticket se pensó para GitHub: elegir la issue fijaba el repo. Con Jira, y con repos de solo issues en GitHub, la issue no dice dónde está el código, y Azure Repos solo entraba pegando la URL.

## Decision

El alta se ordena en Qué (origen GitHub, Jira o escrita a mano; buscador; título e historia editables), Dónde (un repo, varios en hub o hub existente; el repo se elige siempre aparte con un buscador que junta favoritos, recientes, GitHub y Azure Repos; la issue de GitHub solo lo precarga) y Quién (agente y modelo; opciones plegadas), con un resumen fijo encima de Crear. Favoritos marcados con ★ en el propio buscador y gestionables en Ajustes; recientes sacados de los tickets ya creados.

## Rejected alternatives

Mantener el repo ligado a la issue: no sirve para Jira ni para repos de solo issues. Formulario en pasos (asistente): más clics para el caso habitual.
