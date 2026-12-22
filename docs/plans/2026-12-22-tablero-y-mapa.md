---
name: "2026-12-22-tablero-y-mapa"
description: "Encontrar qué necesita atención y navegar por dependencias entre tickets de varios repositorios."
created_at: "2026-12-22T11:21:38Z"
last_implementation_at: "2026-12-22T12:24:42Z"
has_completed_all_phases: false
---

# Tablero y mapa de entregas en Bond

El usuario pidió ejecutar la propuesta del prototipo Bond.html con el tablero como vista inicial. Partimos de bond-app 46dc0c9 (PR #31, navegación y formularios), bond-orchestrator 6a328c1 y bond-hub 1908f04. Las ramas de trabajo de la aplicación y del servicio se llaman feat/ticket-map.

## Decisiones y límites

- [Diseño aprobado](../decisions/2026-12-22-tablero-inicial-y-mapa-nativo-de-entregas-en-bond.md). Un ticket conserva su identidad al cambiar los agentes. El mapa muestra entregas explícitas de un mismo conjunto de trabajo.
- Propuestas técnicas del 22 de diciembre para revisar con el cambio en cada repositorio. La aplicación reutiliza la barra lateral y los mods. El servicio guarda los enlaces y pide confirmar la entrega porque una salida limpia de terminal también produce finished.
- Quedan fuera las ejecuciones automáticas, la publicación de cambios, la sincronización bidireccional con Kanvas y las modificaciones al núcleo. Mantener el acceso a la consola, Supervisor, los dos idiomas y los temas.
- El esquema es aditivo. Las versiones antiguas de Bond podrán seguir leyendo tickets. La edición de dependencias requiere un servicio actualizado. Volver a un orquestador anterior elimina la protección al lanzar.

## P1 · Recorrido completo del tablero a la entrega

- Repos: bond-app, bond-orchestrator
- Responsable de integración: bond-app. Sin requisitos de otra fase.
- [x] Simplificar las tarjetas y señalar preguntas concretas. Mostrar equipo, repositorio, rama y dependencias con acceso a terminales en el panel existente.
- [x] Permitir crear y editar varios requisitos. Persistirlos en SQLite, rechazar ciclos y referencias inválidas, proteger el lanzamiento y actualizar los bloqueos al confirmar una entrega.
- [x] Representar la cadena como grafo por niveles, con foco, navegación por lista y alternancia entre tickets y repositorios. Conservar filtros y selección al volver.
- [x] Leer opcionalmente las relaciones de kanvas.json, permitir asociar identificadores y confirmar los cambios sin modificar el fichero ni importar órdenes.
- [x] Verificar en bond-orchestrator con npm run typecheck y npm test, en bond-app con bun run test:mods y la ventana aislada de scripts/dev. Documentar uso y limitaciones.
- [ ] Revisión del usuario.

### Criterios observables

Con una bifurcación y una unión, distinguir los dos bloqueos inmediatos de los indirectos. Un requisito sin aceptar impide lanzar incluso mediante la API. Tras la aceptación, los dependientes que ya cumplen todos los requisitos quedan listos y el servicio no inicia ejecuciones. Un error al guardar o una lectura de Kanvas nunca debe dejar una edición parcial.

## Progreso

| Fase | Implementación | Verificación | Revisión | Evidencia |
| --- | --- | --- | --- | --- |
| P1 | implemented | passed | pending | Pruebas locales y recorrido en la ventana nativa de Linux |

## Integración en Bond 1.5

La [PR #32](https://github.com/bond-labs-hq/bond-app/pull/32) reúne el mapa, el loop y la navegación de la PR #31. La [PR #29 del orquestador](https://github.com/bond-labs-hq/bond-orchestrator/pull/29) aporta los requisitos y la aceptación de entregas. En la aplicación 1.5.0 se navegó hasta la última página de una columna con 102 tarjetas en una sesión de prueba de 109 tickets. El [plan del loop supervisado](2026-12-22-loop-supervisado.md) describe la ampliación posterior a carpetas locales y clones gestionados.

## Evidencia local

| Entorno | Comprobación | Resultado |
| --- | --- | --- |
| bond-orchestrator | npm run typecheck y npm test con HOME temporal | Tipos correctos y 811 pruebas superadas |
| bond-orchestrator | node --test tests/integration/dockerless.test.ts | 2 pruebas superadas en sesión temporal |
| bond-app | bun run test:mods | 279 pruebas superadas, incluido el renderizado del grafo y de la pregunta |
| bond-app | bun run test:scripts | 248 pruebas superadas |
| bond-app | BOND_LANGUAGE=en cargo test --locked -p bond-app -p herdr-shell -- --test-threads 4 | 1492 pruebas superadas y 8 ignoradas |
| Linux | scripts/dev con otra base de datos y pantalla privada | Ventana, editor, mapa, aceptación y lectura de un proyecto de ejemplo verificados |

En la base temporal, antes de aceptar el #42 había dos tickets listos y tres en espera. Tras aceptar, los tickets #43 y #44 quedaron listos. El #45 siguió esperando ambos y la lista de ejecuciones permaneció vacía. También se comprobó que añadir el #45 como requisito del #43 se rechazaba por ciclo y que añadir el #48 sí se guardaba.

La prueba de Kanvas sustituyó el selector de archivos del sistema por la ruta de un archivo temporal en la copia de prueba del mod. La lectura, vista previa y escritura en la API fueron reales. Solo tras confirmar apareció el requisito del #47 en la base. El #48 mantuvo su estado y su entrega sin aceptar aunque en el archivo constaba como terminado.

La primera prueba simuló la pregunta de Kevin y los agentes. En una segunda prueba se crearon cinco tickets locales en un entorno aislado y se abrieron dos terminales reales de Pi sin modelo ni credenciales. Al elegir a Kevin desde el mapa, Bond intentaba abrir su pestaña dos veces. Tras corregirlo se repitió el recorrido desde cero y se comprobó el foco al alternar entre Kevin, Gru y Kevin. Las capturas están en la carpeta propuesta-bond del espacio de trabajo, en `Prueba-Dockerless.png` y `Prueba-Kevin.png`.

En la primera prueba, previa a la ampliación Dockerless, la API rechazó el loop automático en el ticket local porque exige un hub con contenedor. Se comprobó la delegación directa de Gru a Kevin y que el requisito pendiente impedía iniciar los tickets dependientes. El selector de archivos del sistema sigue pendiente de prueba. La ventana de prueba interactiva usa datos temporales que se eliminan al cerrarla.

## Registros técnicos pendientes de revisión

- bond-app · `2026-12-22-mapa-contextual-en-los-mods-del-tablero-y-agentes`
- bond-orchestrator · `2026-12-22-dependencias-de-tickets-con-aceptacion-explicita-de-entrega`

Los tres registros de esta iniciativa se leen con `bond decisions show`. La revisión global con `bond decisions check` informa de referencias históricas sin resolver en los tres repositorios.
