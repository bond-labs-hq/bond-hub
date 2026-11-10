---
id: "2026-11-10-bond-app-credenciales-de-agentes-sin-api-de-pago-login-desde-ajustes-y-sin-volumenes-compartidos"
title: "bond-app: credenciales de agentes sin API de pago, login desde ajustes y sin volúmenes compartidos"
status: "accepted"
date: "2026-11-10"
decided_by: "agent:claude/refino"
accepted_by: "Usuario, 2026-11-10: \"no quiero pagar por api-token\"; \"no quiero que los containers compartan volumen entre ellos\"; \"Ese paso lo hacemos en las settings del usuario o algo asi, y le permitimos hacer rebuild de la imagen si caducan. Es mas, cada cierto tiempo hay que hacer rebuild, e instalar fixes, updates, etc\""
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-10-bond-app.md"
  - "branch: main"
  - "head: 7b0646e"
---


## Context

P0 probó la autenticación con una API key de proveedor. El usuario no quiere pagar por API ni obligar a los usuarios a hacerlo, y usa su suscripción en varias máquinas.

## Decision

Los agentes de los contenedores no requieren API key de pago. El usuario inicia sesión una vez por agente desde los ajustes de bond-app; los contenedores no comparten volúmenes entre ellos; la imagen se reconstruye (rebuild) periódicamente para instalar actualizaciones y parches, y la credencial no va dentro de la imagen.

## Rejected alternatives

API key de proveedor por run (descartada: coste por token). Montar ~/.claude/.credentials.json del host (descartada: es la sesión completa del usuario). Volumen de login compartido entre contenedores (descartado por el usuario).
