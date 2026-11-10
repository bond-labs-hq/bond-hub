---
id: "2026-11-10-bond-app-la-clave-ssh-de-cada-run-vive-en-un-fichero-0600-y-se-rota-al-reconciliar"
title: "bond-app: la clave SSH de cada run vive en un fichero 0600 y se rota al reconciliar"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «si, me vale» (clave en fichero 0600, solo la ruta por la API, rotación al reconciliar)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: 70fafe0"
---


## Context

Con D13 la API ya no devuelve la clave SSH privada, y la revisión 2 de P1 (N5) vio que P2 no tendría forma de adjuntarse a un run, ni a los que sobreviven a un reinicio.

## Decision

Al arrancar un run, el orquestador guarda la clave SSH efímera en un fichero 0600 dentro de un directorio 0700 propio; la API devuelve solo la ruta, nunca la clave; el fichero se borra al llegar a un estado terminal. Si un run sobrevive a un reinicio y falta su clave, el orquestador genera otra y sustituye authorized_keys en el contenedor por docker exec.

## Rejected alternatives

Devolver la clave por la API autenticada: descartado (D13). Guardarla en SQLite: descartado (revisión 1, H2).
