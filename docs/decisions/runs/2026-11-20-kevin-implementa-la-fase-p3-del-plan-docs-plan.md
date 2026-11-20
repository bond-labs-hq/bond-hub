---
agent: "kevin"
kind: "agy"
branch: "plan/bond-app-modelo-defecto-y-borrado-p3"
base: "main@830a207"
orchestrator: "pi"
started_at: "2026-11-20T11:34:29Z"
finished_at: ""
status: "sent"
commits: []
decisions: []
---

## Request

**2026-11-20T11:34:29Z**

Implementa la fase P3 del plan docs/plans/2026-11-20-bond-app-modelo-defecto-y-borrado.md del hub (sección «P3: Selector de modelo por agente en Nuevo ticket») con la skill plan-execute. Repo: bond-app, rama actual. Resumen del contrato: (1) settings-repo guarda 'pi_models' (JSON string[] ids 'provider/id', corrupto=[]); PUT /setup acepta 'models' (string[] sanitizado) y GET /setup lo devuelve como 'models'. (2) El wizard de bond-settings envía 'models' (los ids completos marcados, con prefijo provider como ya hace con default_model vía piFullId) donde ya manda default_model, y precarga de GET /setup. (3) Diálogo create de bond-board: en init haz GET /setup; con agente pi el campo 'Modelo' es un selector de una opción: primero '(por defecto — <default_model>)' (preseleccionado), luego los models; si GET falla o lista vacía, deja el input libre actual (fallback). Al cambiar a agente != pi oculta el campo y no envíes model. Submit: '(por defecto)' → model null; elegido → 'provider/id'. (4) Tests: setup-api, settings-repo, UI del selector; pasan npm test, npm run test:ui y herdr-app check de bond-board y bond-settings. No toques la semántica de suggestions_model. Commit único git-conventional-commit al terminar con trailer Agent: agy/kevin. Verificación en vivo opcional: PUT con models y GET. Informe con SHA.

[equipo vertical] Trabajas en repos/bond-app, en la rama plan/bond-app-modelo-defecto-y-borrado-p3 del hub bond-hub; commitea solo en ese repo. Eres el único agente de la rama.

[memoria de decisiones] Si registras decisiones con bond, commitea los ficheros de docs/decisions/ en esta rama junto con tu trabajo: viajan con la rama y se revisan con el código. No escribas en el plan ni en docs/decisions/runs/.

## Report


