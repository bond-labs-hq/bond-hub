---
id: "2026-11-23-d-z-agy-se-lanza-con-i-y-la-imagen-hornea-onboarding-y-confianza-de-carpetas"
title: "D-Z: agy se lanza con -i y la imagen hornea onboarding y confianza de carpetas"
status: "accepted"
date: "2026-11-23"
decided_by: "agent:pi"
accepted_by: "«vamos hazlo todo» (usuario, 2026-11-23, aprobando el plan agy completo incluido este diseño)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-20-bond-app-agy-login-oauth.md"
  - "branch: main"
  - "head: 9ec2851"
---


## Context

agy 1.5.12 rechaza el prompt como argumento posicional (solo admite -p/-i/stdin), y en un contenedor nuevo muestra onboarding y pregunta de confianza de carpeta, que colgan los runs headless de bond-app.

## Decision

El launcher de bond-app construye `bond tui --agent agy -- --dangerously-skip-permissions -i <prompt-colapsado>`, y runner/setup.sh hornea en /home/runner/.gemini/antigravity-cli/cache/onboarding.json los flags {consumerOnboardingComplete,enterpriseOnboardingComplete,onboardingComplete}=true más la confianza de carpetas que agy persista, cuando agy está seleccionado.

## Rejected alternatives

Arreglarlo en el repo bond (descartado: bond solo reenvía los args a herdr; el argv lo arma bond-app, así que evitar publicar @jmanuelcorral/bond); modo -p headless puro (perdería el terminal interactivo del tablero).

## Consequences

Ningún cambio ni release en bond; imagen del runner a reconstruir tras setup.sh; si la confianza es por ruta absoluta y no horneable, queda documentada como pendiente.
