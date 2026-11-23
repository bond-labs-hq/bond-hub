---
id: "2026-11-20-d-x-la-credencial-de-agy-es-la-sesion-oauth-obtenida-por-login-oob-pilotado-por-bond-app"
title: "D-X: la credencial de agy es la sesión OAuth obtenida por login OOB pilotado por bond-app"
status: "accepted"
date: "2026-11-20"
decided_by: "agent:pi"
accepted_by: "«me gusta el flujo OAUth de remote ssh» y «venga, pues vamos a ello. Pon a agy a implementarlo» (usuario, 2026-11-20)"
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "plan: docs/plans/2026-11-20-bond-app-agy-login-oauth.md"
  - "branch: main"
  - "head: 9ec2851"
---


## Context

agy (Antigravity CLI) no soporta token por env ni export del OAuth del keyring del host (issues #57/#632). bond-app necesita autenticar agy dentro de contenedores desechables por run. El spike 2026-11-20 verificó que en contenedor sin keyring el flujo OAuth remote-SSH (URL + código) funciona y la sesión queda en ~/.gemini/antigravity-cli/antigravity-oauth-token (0600), portable a contenedores limpios.

## Decision

La credencial de agy en bond-app es el fichero antigravity-oauth-token obtenido con un login OAuth OOB pilotado por el orquestador en un contenedor efímero; se custodia en el data dir (0600, régimen D7) y se inyecta en cada run. Se descartan Gemini API key y ADC.

## Rejected alternatives

Gemini API key vía GEMINI_API_KEY (descartada por el usuario: prefiere su cuenta y cuotas de suscripción, y obligaría a env vars); ADC/gcloud (pago por proyecto GCP, no aplica a cuentas personales); exportar el token del keyring del host (no soportado por agy).

## Consequences

Corregir getAgentConfigPath('agy') a antigravity-oauth-token; rutas nuevas de login en la API; re-leer el fichero tras cada run por la rotación del refresh; sin sesión guardada los runs de agy se bloquean con aviso claro.
