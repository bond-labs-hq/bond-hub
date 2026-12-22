---
name: "2026-12-22-loop-supervisado"
description: "Ejecutar planes por fases con revisión independiente y equipo configurable en cada instalación."
created_at: "2026-12-22T13:40:59Z"
has_completed_all_phases: true
---

# Loop supervisado de Bond

El loop supervisado es la opción inicial. El modo libre conserva el protocolo por iteraciones y las sesiones antiguas. Gru coordina un ticket. El Supervisor global sigue siendo independiente.

## Fases

### P1 · Equipo local y lectura de planes

- Configurar agentes y modelos por rol, con herencia del ticket y del modelo predeterminado del agente. Guardar preferencias locales fuera del repositorio. Copiar el equipo efectivo al iniciar para que los cambios posteriores no afecten al trabajo en curso.
- Detectar planes en docs/plans y project-docs/plans, leer fases, dependencias, progreso y criterios humanos. Tratar la historia sin fichero como una fase.
- Verificar contra planes reales de Emilio en lectura y con casos de rutas inválidas, ciclos y configuraciones erróneas.

### P2 · Desarrollo, revisión e integración

- Dependencies: P1.
- Crear worktrees aislados para desarrollar y revisar cada fase. Mantener el desarrollo en el mismo ticket y crear una revisión nueva por ronda. Exigir veredicto independiente ligado al commit y comprobar el árbol antes de avanzar.
- Tras tres revisiones fallidas por defecto, pedir intervención. Guardar los pasos, informes, verificaciones y commits. Permitir pausar, reanudar y detener. Separar el resultado técnico de la aceptación de la persona.
- Integrar en la rama del ticket. Evitar cambios automáticos en main, publicación y ejecución de órdenes extraídas del texto del plan. Probar con Git y terminales locales desechables.

### P3 · Interfaz

- Dependencies: P1, P2.
- Ajustes del equipo, modalidad, límite por fase, opciones de ejecución y controles en español e inglés. Mostrar fases y evidencias en Agentes y en el detalle del mapa.
- Verificar formularios, navegación y ciclos de corrección. Probar la aplicación en una instancia aislada.

### P4 · Validación y documentación

- Dependencies: P3.
- Ejecutar pruebas de regresión, documentar configuración, alcance y recuperación. Dejar constancia de las pruebas que requieran otros entornos.

## Progreso

| Fase | Implementación | Verificación | Revisión |
| --- | --- | --- | --- |
| P1 | implemented | passed | pendiente de revisión humana |
| P2 | implemented | passed | pendiente de revisión humana |
| P3 | implemented | passed | pendiente de revisión humana |
| P4 | implemented | passed | pendiente de revisión humana |

## Validación local

- El orquestador superó `npm run typecheck` y las 820 pruebas de `npm test`.
- Las siete pruebas de integración de `dockerless.test.ts` y `host-run-hc.test.ts` pasaron con terminales reales en sesiones aisladas, Git y agentes simulados. Cubren la carpeta existente y el clon gestionado. Se comprobó que la rama de trabajo recibió los cambios y que la carpeta original conservó su rama.
- Se probaron correcciones, SHA obsoleto, revisión desde un agente incorrecto, fallo de verificación, pausa, cierre de terminal, reanudación, aceptación humana y bloqueo de entrega anticipada.
- La aplicación compiló y pasó las 281 pruebas de `bun run test:mods`. En una instancia aislada se guardó un equipo local, se volvió a abrir Ajustes, se ejecutó un plan de dos fases con una prueba adicional y se aceptó el resultado desde Agentes. Se comprobó el detalle del mapa.
- En lectura, se reconocieron los 27 planes de Emilio con encabezados de fase o etapa. La hoja de ruta y el informe de evidencias carecen de esos encabezados. Se comprobó el reconocimiento de las fases ya revisadas y de la fase manual pendiente.
- No se ejecutaron modelos comerciales, un hub con Docker ni publicaciones remotas. La prueba local deja pendiente la revisión humana del cambio. El plan original de cada loop se conserva intacto y el progreso se persiste en el run y su registro.

## Comprobaciones de la versión 1.5

La compilación de la aplicación con el mapa y las correcciones de navegación superó 282 pruebas de mods. Se repitieron las 820 pruebas del orquestador y las siete pruebas de integración Dockerless al integrar el manejo de terminales de otros tickets. La CLI superó 845 pruebas locales. El paquete del orquestador descargado desde GitHub se instaló en una carpeta temporal y devolvió la versión 0.9.0.

[Equipo en Ajustes](https://github.com/bond-labs-hq/bond-docs/blob/main/docs/public/media/bond-15-team.png) · [Mapa de ejemplo](https://github.com/bond-labs-hq/bond-docs/blob/main/docs/public/media/bond-15-map.png)
