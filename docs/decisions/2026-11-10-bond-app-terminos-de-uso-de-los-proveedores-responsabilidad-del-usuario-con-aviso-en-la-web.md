---
id: "2026-11-10-bond-app-terminos-de-uso-de-los-proveedores-responsabilidad-del-usuario-con-aviso-en-la-web"
title: "bond-app: términos de uso de los proveedores, responsabilidad del usuario con aviso en la web"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/reviewer-1"
accepted_by: "usuario, 2026-11-10, en conversación: «Eso a nosotros nos da igual, estamos montando una herramienta, pondremos un disclaimer en la web y listo.»"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: 026c1c4"
---


## Context

El plan tenía como riesgo abierto si los términos de cada proveedor permiten usar el login de suscripción dentro de contenedores locales, y pedía comprobarlo antes de aceptar P-D7.

## Decision

bond-app es una herramienta: no comprueba ni garantiza los términos de uso de cada proveedor. Cumplirlos es responsabilidad de quien la usa, y la web del proyecto lo dirá en un aviso (disclaimer). Ya no es requisito para aceptar P-D7.

## Rejected alternatives

Verificar los términos de cada proveedor antes de aceptar P-D7: descartado por el usuario.
