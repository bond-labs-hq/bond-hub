# bond-hub

Instrucciones del proyecto para todos los agentes de código que lo usan (vía bond).
Las personales de cada uno van en su configuración global; aquí, solo lo de este repo.

## Qué es

<!-- Una o dos frases: qué hace este proyecto y para quién. -->

## Cómo se trabaja aquí

<!-- Comandos exactos para instalar, compilar, probar y lintar. Convenciones que importan. -->

## Qué no hacer

<!-- Ficheros generados que no se editan, zonas delicadas, dependencias que no se añaden. -->

<!-- >>> bond:hub >>> generado por `bond sync`; no editar -->
## El hub: sesión y reglas

Este repo es un hub de bond: agrupa la sesión declarada en `hub.toml` —el hub y sus repos
enlazados— y sirve de puesto desde el que coordinarlos. Este bloque lo generan `bond sync`,
`bond hub init` y `bond hub add` a partir de `hub.toml`: no lo edites aquí; si cambia la
sesión, cambia `hub.toml` y pasa `bond sync`.

### Repos de la sesión

| REPO | RUTA | BASE | ENLACE | AGENTE | DESCRIPCIÓN |
| --- | --- | --- | --- | --- | --- |
| bond-hub *(el hub)* | `.` | main | - | - | - |
| bond | `repos/bond` | main | symlink | - | - |
| bond-app | `repos/bond-app` | main | symlink | - | - |
| bond-docs | `repos/bond-docs` | main | symlink | - | - |
| bond-orchestrator | `repos/bond-orchestrator` | main | symlink | - | Orquestador: servidor local, engine de runs y loop de bond |

### Reglas del hub

- No edites los repos enlazados (`repos/`) desde el hub: cada repo tiene sus propias reglas
  y su agente. El trabajo en un repo va por `bond team <rama>` —una rama vertical, un agente
  por repo—, en el worktree de ese repo.
- En el hub se coordina la sesión: los planes viven en `docs/plans/` y las decisiones en
  `docs/decisions/`; desde aquí se lanza el trabajo sobre los repos y se revisa lo que vuelve.
- `bond hub check` revisa el estado de cada repo de la sesión y `bond hub sync` deja el disco
  como dice `hub.toml`.
<!-- <<< bond:hub <<< -->
