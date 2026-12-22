---
name: "2026-12-21-bond-app-revision-ui"
description: "Crear tickets sin bloqueos, editar textos largos y volver del supervisor conservando el trabajo en la aplicación de escritorio de Bond."
created_at: "2026-12-21T15:59:19Z"
last_implementation_at: "2026-12-22T09:58:30Z"
has_completed_all_phases: false
---

# Revisión de la interfaz de Bond

## Fuente y revisión

- Solicitud del 21 de diciembre de 2026. Revisar la interfaz de escritorio, en particular Historia, loop, Dockerless y el regreso desde Supervisor.
- Base local de `bond-labs-hq` en `main`. Hub `e768bcd`, `bond-app` 1.4.0 en `51a3ad7` y contrato de `bond-orchestrator` 0.8.0 en `6a328c1`. Revalidar estas referencias al ejecutar.
- Referencias de diseño en esas revisiones. [Layout](../../repos/bond-app/defaults/layouts/bond.json), [estilos de Bond](../../repos/bond-app/defaults/mods/bond-board/brand.js), [ticket sin contenedor](2026-12-09-bond-ticket-sin-contenedor.md) y [port del supervisor](2026-12-18-port-supervisor-bond-app-org.md).
- El usuario aprobó el contenido y el destino el 21 de diciembre de 2026 con «Sí, guardar el plan y sus decisiones». El usuario autorizó después ejecutar P1 en un worktree Git sin otro agente y guardar el avance en commits locales.

## Objetivo y alcance

La persona puede redactar y revisar un encargo largo, saber dónde se ejecutará, corregir un error sin perder el borrador y consultar al supervisor sin perder el ticket. Priorizar tareas bloqueadas, después edición y navegación, y por último coherencia general.

Las cuatro fases corresponden a la aplicación nativa GPUI y sus módulos. Conservar su identidad visual, las traducciones, los datos existentes y la semántica del orquestador. Quedan fuera cambiar la API, habilitar loops en carpetas, rediseñar el sitio web, migrar perfiles o lanzar agentes reales. Trabajar desde el hub con `bond team` y el worktree de `bond-app` cuando se autorice la ejecución. Los enlaces de `repos/` sirven para consultar.

## Qué se comprobó

Se usó una ventana Linux aislada en Weston y Xwayland, en español, con tema claro, zoom 100 %, perfil temporal y API de prueba desconectada. El ejecutable de depuración mostraba 1.3.4. Se compararon el layout y los ocho directorios de módulos Bond cargados con el código de 1.4.0. Solo difería la constante generada de versión de la barra. Para abrir el diálogo de loop sin un run se redirigió temporalmente un botón de la copia de prueba al diálogo original con datos ficticios. El diálogo y su lógica se mantuvieron intactos.

**Límites de la evidencia.** Se probó la rueda simulada, sin panel táctil físico, proveedor, credenciales ni sesión real. Las comprobaciones de teclado completo, pegado, otros sistemas, tema oscuro, inglés y datos en vivo quedan en las fases. No se ha certificado el binario publicado. Las rutas de código siguientes son relativas a `bond-app/defaults/mods/` salvo indicación expresa.

| Prioridad | Hallazgo y reproducción | Efecto observable | Fase |
| --- | --- | --- | --- |
| Bloqueante | Nuevo ticket → Pi → Opciones → Sin contenedor → Crear ticket. [bond-board/main.js](../../repos/bond-app/defaults/mods/bond-board/main.js#L596) | El manejador usa `rows` y `t` de la vista. Se registró `rows is not defined` antes de validar o enviar. | P1 |
| Alta | Supervisor → desplazar el lateral, o pulsar Supervisor de nuevo y volver. [Cabecera](../../repos/bond-app/defaults/mods/bond-supervisor/main.js#L776) y [entrada](../../repos/bond-app/defaults/mods/bond-titlebar/main.js#L322) | «← Volver» mide 22 px de alto y sale de la vista. Al repetir la entrada se guardó el tablero ya reducido a 38 px. Volver dejó la consola abierta y el tablero reducido. La cruz solo oculta el lateral. | P1 |
| Alta | Nuevo ticket a 960 × 600, bajar hasta Quién y enviar vacío. `bond-board/main.js` 645–654 y 2727 | Se ve el error de destino, mientras el título obligatorio queda arriba. Además, al plegar Opciones el resumen de errores omite memoria según el código. | P2 |
| Alta | [Iniciar loop](../../repos/bond-app/defaults/mods/bond-agents/main.js#L830), escribir 20 líneas y reducir a 900 × 520 | El contador seguía en 0/2000. Con un error de API solo quedaban dos líneas visibles antes de desplazar el formulario. La altura del campo y la zona visible del diálogo pueden diferir. | P2 |
| Alta | Menú → Nuevo ticket Dockerless a 1280 × 820. [Alta](../../repos/bond-app/defaults/mods/bond-board/main.js#L2777) | Los botones de agente aparecen parcialmente cortados en el diálogo de 540 × 390. Enviar sin título ni ruta intenta llamar a la API. Solo se envían cuatro campos. | P3 |
| Alta | Reducir la ventana a 800 × 520 con el lateral abierto. `bond-titlebar/main.js` 622–665 | El extremo derecho corta el acceso a Supervisor. El buscador conserva 180 px y las acciones comparten una fila rígida. | P4 |
| Media | API caída en alta, Ajustes y Supervisor | Aparecen rutas técnicas en inglés dentro de la UI española. En Supervisor se repite el fallo en el panel y el aviso flotante, que tapa información. | P4 |

### El desplazamiento necesita dos pruebas distintas

Con el puntero dentro de Historia, en el ticket normal la rueda pasó de las líneas 16–18 a 10–12. En Dockerless pasó de 10–12 a 1–3 y en el loop de 14–20 a 1–8. **La ausencia total de desplazamiento no se reprodujo en este entorno.** Sí se observaron campos parcialmente visibles y poca superficie de lectura. El ticket reserva 80 px con relleno y apenas muestra tres líneas completas. Una barra del formulario puede coincidir con la del campo.

El [control nativo](../../repos/bond-app/vendor/gpui-kit/crates/base/src/input/base/state.rs#L3145) ya maneja la rueda y permite continuar en el padre al llegar al límite. Comparar interior, relleno, bordes y zona exterior antes de modificarlo. Los [tests de diálogo](../../repos/bond-app/tests/mods/mods.test.ts#L2127) comprueban la presencia del scroll en el código. Añadir comprobaciones de lo que realmente se mueve. Conservar los pies de acciones fijos, el estado del editor y el desplazamiento horizontal de las pestañas activas.

## Decisiones aceptadas por el usuario el 21 de diciembre de 2026

1. [Conservar el origen al volver del supervisor](../decisions/2026-12-21-volver-del-supervisor-al-trabajo-de-origen.md).
2. [Unificar la edición de textos largos](../decisions/2026-12-21-edicion-de-textos-largos-en-bond.md).
3. [Ofrecer Carpeta local en Nuevo ticket](../decisions/2026-12-21-carpeta-local-desde-nuevo-ticket.md).
4. [Verificar visualmente los flujos](../decisions/2026-12-21-verificacion-visual-de-los-flujos-de-bond.md).

## Fases

### P1. Crear con Pi y recuperar el trabajo al salir del supervisor

- Repos: bond-app
- Responsable de la entrega — agente de aplicación. Sin dependencias.
- Contratos afectados — `create()`, `validateNewTicket`, `bond.supervisor.return`, `captureReturnState`, `returnToWork` y `restoreSteps`.
- [x] Sacar del envío el código de presentación del modelo local. Mantener el aviso en Quién. Probar el clic real con datos inválidos y válidos, para creación manual y desde PR, con Pi y otro agente.
- [x] Reservar una cabecera fija con «← Volver al tablero» o «← Volver al ticket». Hacer accesible el retorno desde la barra cuando el lateral esté oculto. Distinguir «Ocultar panel» de abandonar la vista. Resolver el lateral mínimo de 160 px sin cortar la acción.
- [x] Guardar el origen una vez por visita. Restaurar visibilidad, tamaños, selección y foco. Comprobar la transición explícita «Ir al ticket» para que una visita posterior tenga el origen correcto.
- **Aceptación.** El formulario inválido explica el problema y el válido envía una sola petición. Con Pi local se omite el modelo de contenedor. Tras dos entradas, desplazamiento, ocultación o fallo de API se vuelve con una acción visible. El origen desaparecido conduce al tablero con aviso. Ningún retorno cierra una terminal ni duplica sesiones.
- **Verificación.** Ampliar `tests/mods/board-models.test.ts`, `supervisor-entry.test.ts` y `supervisor-redesign.test.ts` con el manejador y secuencias de navegación. Comparar capturas del tablero y de un ticket antes y después, con consola visible y oculta. Probar el arranque con un doble local.
- **Riesgo.** Una referencia antigua puede devolver al ticket equivocado. Limpiar el estado al finalizar la visita y probar layouts sin alguno de los paneles.
- [ ] Ejecutar las comprobaciones comunes, adjuntar evidencia y solicitar revisión de P1.

### P2. Editar y validar textos largos sin perder la posición

- Repos: bond-app
- Responsable de la entrega — agente de aplicación. Depende de P1 aceptada para verificar el ciclo completo de envío.
- Contratos afectados — Historia en alta manual, issue, PR y carpeta, instrucciones y mensaje del loop, aviso al agente, traspaso al relanzar y campos multilínea de Ajustes. Mantener `story`, `instructions` y `text` con sus límites y tratamiento actual del vacío.
- [x] Reproducir primero con el binario construido de la revisión de trabajo. Registrar sistema, escala, dispositivo, posición del puntero y foco. Comparar `TextareaState.set_rows`, altura del marco y recorte del contenedor. Corregir en los módulos donde se confirme el fallo.
- [x] Dar al texto una altura legible que se adapte al espacio. Probar crecimiento acotado y una vista ampliada si hace falta. Hacer perceptible el desbordamiento y mantener a la vista el cursor al editar y redimensionar. Evitar una tercera zona de scroll.
- [ ] Completar la comprobación del cursor al pegar y deshacer, y probar el desplazamiento con panel táctil físico.
- [x] Actualizar el contador en cada cambio con la misma regla que `loopStartBody` y `loopMessageBody`. Mostrar el primer error, abrir Opciones si procede y enfocar el campo. Mantener título e Historia al corregir. Proteger los cambios manuales frente a una respuesta tardía de issue o PR que reemplace el texto.
- **Aceptación.** En textos de 1, 20 y 100 líneas y un párrafo largo sin saltos se llega al inicio y final. Dentro del campo se mueve el texto, al llegar al límite se puede continuar por el formulario y fuera se mueve el formulario. Selección, pegado, deshacer y cambio de tamaño mantienen contenido y posición. El pie permanece accesible. Verificar 1999, 2000 y 2001 caracteres, mensaje vacío, instrucciones opcionales y memoria inválida con Opciones plegadas.
- **Verificación.** Probar rueda, panel táctil, arrastre de barra, flechas, Inicio/Fin y avance de página. Comparar la primera línea visible y la posición del título y pie en cada paso. Probar el loop con cero y muchos planes. Añadir pruebas de contador, validación y conservación del cuerpo enviado.
- **Riesgo.** El motor de texto es compartido. Si un ejemplo mínimo confirma un fallo nativo, delimitarlo y añadir una prueba en la capa afectada antes de extender el cambio. Evitar cambios de API pública.
- [x] Ejecutar las comprobaciones comunes, documentar combinaciones no probadas y solicitar revisión de P2.

### P3. Completar Dockerless y explicar dónde trabajará el agente

- Repos: bond-app
- Responsable de la entrega — agente de aplicación. Depende de P2 aceptada para reutilizar la edición y la validación.
- Contratos afectados — aperturas de `create` y `create-dockerless`, resumen, validación y `POST /tickets`. Referencia de lectura en [ticket-repo.ts](../../repos/bond-orchestrator/src/db/ticket-repo.ts#L211). Conservar los valores por defecto del servidor.

| Aspecto | Contenedor | Clon sin contenedor | Carpeta local Dockerless |
| --- | --- | --- | --- |
| Destino | Repositorio o hub aislado | Clon propio por ejecución en el equipo, `host: true` | Directorio existente en el equipo, solo `host_path` |
| Contenido común | Título, Historia, agente, resumen, tiempo límite y Supervisable | Igual | Igual |
| Origen | Manual, issue, PR o rama compatibles | Los del repo individual | Historia manual, sin asociar una issue, PR o rama remota |
| Modelo de Pi | Selección de la aplicación | Configuración local | Configuración local |
| Opciones específicas | Memoria, Docker y otras integraciones según disponibilidad. Loop en hub | Sin opciones de contenedor ni loop | Sin opciones de contenedor, Bondificar, verificación de repo ni loop |

- [x] Ofrecer «Carpeta local» al abrir Nuevo ticket. Mantener el acceso rápido del menú con ese destino preseleccionado. Reutilizar la composición Qué, Dónde y Quién, el editor y el pie de confirmación. Mostrar completa la selección del agente.
- [x] Informar antes de crear y lanzar de que se modifican archivos en esa carpeta con el usuario y sesiones locales. Mostrar ruta completa consultable, agente, supervisión y límite. Distinguir creación de lanzamiento.
- [x] Validar título y ruta absoluta con mensajes junto al campo. Mapear la respuesta del servidor para carpetas inexistentes. Ofrecer Supervisable marcado inicialmente y enviar la elección explícita. Conservar el tiempo límite inicial de 0 minutos, sin límite. Limpiar opciones incompatibles del cuerpo al cambiar de modo sin perder el borrador común.
- **Aceptación.** Las dos entradas a Carpeta local generan el mismo cuerpo. Con título o ruta vacíos no hay petición. Se preserva `supervisable: false`, y nunca se mezclan `host` y `host_path`. Una ruta con espacios y caracteres acentuados se muestra y envía completa. Un fallo conserva los datos y permite corregir y reintentar. Las tarjetas y menús mantienen las acciones propias de cada modo.
- **Verificación.** Probar las tres columnas con Pi y otro agente, comparar cuerpos enviados a un doble y hacer un alta sin lanzamiento en un entorno desechable. Revisar `tests/mods/local-run-space.test.ts`, `ticket-memory.test.ts` y `board-models.test.ts` junto a las pruebas nuevas del diálogo.
- **Riesgo.** Unificar la apariencia puede confundir clon y carpeta. Verificar que se identifica el destino antes del envío y en la confirmación de lanzamiento. No usar una carpeta de trabajo real para las pruebas.
- [x] Ejecutar las comprobaciones comunes, adjuntar la comparación de destinos y solicitar revisión de P3.

### P4. Conservar controles, orientación y legibilidad en toda la aplicación

- Repos: bond-app
- Responsable de la entrega — agente de aplicación. Depende de P1–P3 aceptadas para verificar los recorridos completos.
- Contratos afectados — navegación, traducciones ES/EN, temas, foco, avisos y estados de carga, vacío, error y recuperación. Conservar los atajos y la apariencia actual de Bond.

| Superficie | Qué revisar y cómo comprobar el resultado |
| --- | --- |
| Barra superior y estado | Reducir primero el buscador y agrupar indicadores secundarios cuando falte ancho. Nuevo ticket, Supervisor y su retorno siguen accesibles con actualizaciones, integraciones y avisos pendientes. |
| Tablero, filtros y sesión | Probar cinco columnas, una ampliada y 100 tarjetas en una columna. Al bajar deben seguir identificables el estado y la salida de la vista ampliada. Verificar títulos largos, ruta, rama, filtros sin resultados y selección al volver. |
| Agentes, consola, paneles y pestañas | Lateral a 160, 240 y 420 px. Probar muchos agentes y pestañas, agente bloqueado, análisis, relanzamiento, mensaje y división de panel. La pestaña activa se mantiene visible y se distingue ocultar de cerrar. |
| Supervisor | Verificar cola larga, histórico, vigilia, resolución de propuestas, sesión desactivada, reconexión y ticket desaparecido. Mantener visibles el contexto y la vuelta durante la lectura. |
| Bienvenida, asistente, Ajustes y temas | Completar el recorrido con y sin configuración. Verificar navegación lateral, scroll en formularios de credenciales y modelos con datos ficticios, reintento y cambio de tema e idioma. |
| Hubs, catálogos y selectores | Probar muchas ramas, repos y resultados de issue o PR, identificadores extensos y errores remotos. Poder elegir, corregir y cancelar sin perder la selección. |
| Acciones y confirmaciones | Revisar lanzamiento, mensajes, memoria, túneles, entrega, cancelación y borrado con dobles. Mantener visible el objeto afectado, la acción principal y una salida segura, incluso con un mensaje largo. |

- [ ] Reproducir primero los riesgos pendientes de la tabla y corregir los fallos confirmados. Priorizar accesos cortados, acciones destructivas ambiguas y bloqueos de teclado.
- [x] Dar un mensaje breve y localizado por fallo con una vía de recuperación. Dejar el detalle técnico consultable. No repetir el mismo error en varios avisos ni mostrar secretos.
- [ ] Verificar orden y señal de foco, navegación con Tab y Mayús+Tab, activación con teclado, Escape y devolución del foco. Enter añade una línea en un editor multilínea. Revisar etiquetas de iconos, contraste y estados que dependan solo del color.
- **Aceptación.** Los controles esenciales siguen visibles o se alcanzan por una acción identificable. No hay texto crítico cortado, solapamientos ni acciones tapadas al redimensionar. Las listas permiten llegar al último elemento sin perder el contexto. Al desconectar y reconectar la API se conserva el borrador. El regreso desde un diálogo no ejecuta una acción accidental.
- **Verificación.** Aplicar la matriz común y documentar por superficie los casos correctos, fallidos o pendientes. Comprobar la fluidez de listas con datos sintéticos, cambios de selección y búsquedas. Si se observa una pausa, medirla antes de cambiar el renderizado.
- **Riesgo.** Compactar filas puede esconder acciones. Contrastar el acceso mediante ratón y teclado a ambos anchos y comprobar las dos traducciones antes de aceptar.
- [x] Ejecutar las comprobaciones comunes, entregar la matriz con evidencias y solicitar revisión final.

## Comprobaciones comunes y evidencias

1. En el worktree de `bond-app`, usar `npm run test:mods` y `npm run test:scripts`. Antes de cerrar la revisión completa ejecutar `just check` en Linux. Si cambia una capa nativa, incluir su prueba específica. Comprobar que los tests que usan el ejecutable no se omiten por falta de binario.
2. Construir y comprobar la versión bajo prueba. En Linux usar `scripts/sandbox up` con nombre y HOME propios, `scripts/sandbox shot` para las capturas y `scripts/sandbox down` al terminar. Usar dobles locales o un orquestador aislado con datos temporales. No mandar entrada a la ventana personal.
3. En cada fase repetir los casos afectados a 1280 × 820 y 960 × 600. Usar 800 × 520 como prueba de estrés y 1440 × 900 para revisar aprovechamiento del espacio. Cubrir zoom 100 % y 125 %, español e inglés, tema claro y oscuro. Alternar combinaciones y repetir cada fallo con su configuración original. Estas dimensiones son muestras de prueba, no nuevos mínimos del producto.
4. Guardar revisión, entorno, entrada, pasos, resultado esperado y observado, capturas comparables sin información privada y resultado de los comandos. Para scroll, registrar primera y última línea visibles y posición de los botones. Para navegación, comparar selección, foco, terminales y tamaños. Marcar los dispositivos o plataformas no disponibles como pendientes.
5. Actualizar `defaults/AGENTS.md` y las guías de usuario afectadas en el mismo cambio si varía la forma de usar una función. Revisar que cada nuevo texto tenga su traducción. No dar por resuelto un fallo solo porque el componente aparezca en el árbol.

## Progreso

| Fase | Implementación | Verificación | Revisión | Evidencia de ejecución |
| --- | --- | --- | --- | --- |
| P1 | implemented | partial | pending | bond-app `097a5a1` en `fix/ui-p1`, [PR #31](https://github.com/bond-labs-hq/bond-app/pull/31). 506 pruebas de aplicación y 21 de supervisor del orquestador. Ver resultados y límites abajo. |
| P2 | implemented | partial | pending | `f5e6403` en la PR #31. Las pruebas de edición y sus límites se detallan abajo. |
| P3 | implemented | passed | pending | [`631cf01`](https://github.com/bond-labs-hq/bond-app/pull/31/commits/631cf01c07827a3fb8af86d04fc225f57b7815be) en la PR #31. Verificación local en Linux. |
| P4 | implemented | partial | pending | `f232fcc`, `1192713` y [`1748e63`](https://github.com/bond-labs-hq/bond-app/pull/31/commits/1748e639308a26aa71d94e62e825a0b6009b81d2) en la PR #31. Matriz y límites de la verificación visual al final. |

### Evidencia de P1 del 21 de diciembre de 2026

- Worktree `~/gitrepos/bond-labs-hq/bond-app-ui-p1`, base `51a3ad7`. Compilación local de Bond 1.4.0 en Linux con `cargo build --locked`. Pasaron `npm run test:mods` (258, ninguna omitida) y `npm run test:scripts` (248). Las pruebas cubren doble clic, navegación a otro ticket, pérdida de ticket o espacio, foco y respuestas tardías.
- En Weston con perfil temporal, español, tema claro, 100 % y API simulada, se probó a 1280 × 820 la creación manual y desde PR sin contenedor con Pi y Claude. Cuatro altas válidas, una petición por alta, sin modelo de contenedor. Los intentos inválidos no generaron altas. El error de título puede quedar fuera de la vista al bajar a Opciones, pendiente de P2.
- Desde el tablero, entrar dos veces, desplazar el lateral hasta el fondo y volver restauró el tablero con la consola oculta. La acción siguió visible a 160 px de lateral. Desde un ticket, ocultar el lateral y volver desde la barra recuperó la selección y la consola abierta. Capturas temporales en `/tmp/bond-ui-p1.Wibwy10a/` (board, thin, back, ticket, hidden y backTicket en PNG). Entorno aislado cerrado al finalizar.
- Con estadísticas cargadas, a 960 × 600 y 800 × 520 se recorta la entrada a Supervisor. A 1440 × 900 queda junto al borde derecho. Revisar la distribución de la barra en P4. Faltan recorridos completos en esos tamaños, inglés, oscuro, 125 %, error de API y comprobación con terminal activa. El doble devolvía «detenido» tras pedir el arranque y recibió varias solicitudes al volver a entrar. Repetir con un doble que conserve el estado de arranque para comprobar la reutilización. No se lanzaron agentes reales.

### Verificación adicional de P1

- Weston, Bond `097a5a1`, inglés y tema oscuro. A 960 × 600, con zoom 100 %, lateral de 160 px y API simulada respondiendo 503, «Back to board» siguió visible. Ocultar el lateral y pulsar la acción en la barra restauró el tablero y ocultó la consola. A 125 % se observó recorte del acceso al Supervisor incluso en la ventana amplia. Queda por probar el ciclo completo a esa escala.
- Al entrar dos veces a 1280 × 820, con un doble que conserva el estado `starting`, la app envió dos solicitudes de arranque. En el orquestador `6a328c1`, `bun test tests/unit/supervisor.test.ts` pasó 21 pruebas, incluidas la reutilización del terminal y la creación de un solo terminal ante dos arranques concurrentes. El recorrido de vuelta con una terminal activa se comprobó durante la revisión de P4.
- Capturas temporales en `/tmp/bond-ui-followup._yzofx6k/`. Se cerró el entorno aislado al terminar.

### Evidencia de P2 del 21 de diciembre de 2026

- `bond-app-ui-p2`, base `097a5a1`. Historia crece de 5 a 9 líneas. Los campos del loop actualizan el contador al editar. Se conserva el borrador ante respuestas tardías y se abre Opciones para corregir memoria. Pasaron 262 pruebas de módulos y 248 de scripts.
- Weston y API simulada, español en claro al 100 % e inglés en oscuro al 125 %. La prueba de Historia recorrió el inicio y el final y el doble recibió las 100 líneas. Se probó el diálogo del loop con 0 y 24 planes. Se rechazaron 2001 caracteres y se enviaron 2000. La memoria inválida con Opciones plegadas recibió el foco.
- Capturas temporales en `/tmp/bond-ui-p2._6blu_cn/` (storyStart, storyEnd, memoryFocus, manyPlans y accepted2000). Quedan pendientes el panel táctil físico y la verificación completa del pegado y deshacer.

### Evidencia de P3 del 22 de diciembre de 2026

- En el mismo worktree, base `f5e6403`, se integró Carpeta local en Nuevo ticket. El menú Dockerless abre el mismo formulario con esa opción marcada. Se actualizó `defaults/AGENTS.md`. El resumen de creación y la confirmación de lanzamiento muestran la ruta, el agente, la supervisión y el límite. Crear deja el ticket en Ready.
- Linux, Bond 1.4.0, `cargo build --locked`. Pasaron `npm run test:mods` (269, 0 omitidas), `npm run test:scripts` (248) y `git diff --check`. Las 82 pruebas específicas forman parte de las 269. Los manejadores se ejercitaron con Pi y Claude y una API de prueba.

| Destino | Resultado al cambiar de modo y enviar |
| --- | --- |
| Contenedor | Se envían el repositorio y la memoria configurada. Pi admite el modelo seleccionado. Se omite `host_path`. |
| Clon local | Se envían el repositorio y `host: true`. Se omiten la ruta de carpeta, el modelo de contenedor y la memoria. |
| Carpeta local | Solo se envían `title`, `story`, `agent`, `host_path`, `supervisable` y `timeout_minutes`. Se conserva la historia de 100 líneas al cambiar de modo. |

- Weston aislado, español en claro al 100 % a 1280 × 820. Las dos entradas produjeron peticiones idénticas con Pi, ruta con espacios y tilde, supervisión desmarcada y 45 minutos. El envío vacío no llegó a la API. Tras la respuesta de carpeta inexistente se pudo corregir la ruta conservando el borrador. Se abrió la confirmación de lanzamiento y se canceló. Se comprobó el desplazamiento a 960 × 600 y 800 × 520.
- En inglés en oscuro al 125 % se revisó el formulario a 1440 × 900 y 1280 × 820, y la selección de agente a 960 × 600. A 800 × 520 se creó con Claude, supervisión activa y límite 0. En ese tamaño el pie tapaba el error de 1441 minutos. Tras corregir el desplazamiento se leyó el mensaje completo, se corrigió a 144 y se envió una sola vez. La barra general aún recorta acciones en ventanas estrechas, pendiente de P4.
- Se reprodujo el envío de Pi en `TicketRepository.create` del orquestador `6a328c1` con SQLite en memoria y una carpeta temporal. Se comprobó el rechazo de la ruta inexistente, el estado `ready` y la conservación de los seis campos. No se lanzó ningún agente. Las pruebas de ventana usaron un doble HTTP. No se probaron ventanas nativas de macOS o Windows.
- Capturas temporales en `/tmp/bondp3.tN4aT3xl/` (folder, menuopen, rejected, launch, engSmall, engLaunch, wideFolder, smallTime y smallTimeFixed). Se cerraron los entornos aislados. La PR incluye la comparación y solicita revisión de los tres destinos.

### Evidencia de P4 del 22 de diciembre de 2026

Se comparó `631cf01` con los cambios de P4 en Linux, Bond 1.4.0 de depuración, Weston y Xwayland, con perfil temporal, API local simulada y datos ficticios. Se alternaron ES claro al 100 %, EN oscuro al 125 % y ES oscuro al 125 %. Se probaron 1280 × 820, 960 × 600, 800 × 520 y 1440 × 900. Las combinaciones no fueron exhaustivas. Se cerraron los entornos aislados.

| Superficie | Pasos y resultado observado | Evidencias y límites |
| --- | --- | --- |
| Barra superior y estado | A 960 × 600 con cinco estados, integraciones y actualización, antes desaparecían las acciones a la derecha del buscador. Ahora «Columnas» conserva los filtros y quedan a la vista «Nuevo ticket» y «Supervisor». A 800 × 520 se mantiene la vuelta con 40 propuestas. | `before960`, `after960`, `tabColumns`, `supDisabled`. Los controles nativos de otras plataformas quedan pendientes. |
| Tablero y sesión | Ampliar Listos y bajar desde la primera tarjeta hasta las 93–100 mantiene arriba el estado, el contador y «Ver todas las columnas». A 125 % se corrigió el cálculo del ancho y el encabezado pasa a dos líneas con el lateral a 420 px. El filtro sin resultados ofrece quitarlo. Al volver del supervisor se conserva la columna. | `beforeScroll`, `last100`, `zoomWidePanel`, `esReturned`. No se observó una pausa que justificara cambiar el renderizado del tablero. La revisión posterior confirmó la vuelta a la pestaña del ticket con dos terminales activas. |
| Agentes, consola y pestañas | Lateral a 160, 240 y 420 px con el cierre accesible. Se retiró la segunda acción de ocultar la consola que usaba un aspa de cierre. Las pruebas cubren visibilidad de pestañas y avisos de agentes terminados. | `zoomAlone`, `more960`, `zoomWidePanel`. Pendiente recorrer con muchos agentes reales, bloqueo, análisis, relanzamiento, mensaje y división de panel. |
| Supervisor | A 160 px quedaban fuera las decisiones. Tras desplazar la cola se ven el contexto, Aprobar, Rechazar y la vuelta fija. Un rechazo al doble produjo una sola petición y el contador pasó de 40 a 39. La sesión desactivada muestra la causa y ofrece la vuelta. | `sup160`, `supScrolled`, `supEnScroll`, `rejected`, `returned`, `supDisabled`. Historial, vigilia y pérdida del origen tienen cobertura automática. Falta reconexión con terminal real. |
| Bienvenida, asistente, Ajustes y temas | En inglés a 800 × 520 se llegó a Guardar y Eliminar en Jira sin desplazar el menú. El token ficticio se mostró enmascarado. Tras previsualizar el modo claro, Escape recuperó el oscuro y el zoom. Cancelar también restauró la pareja de temas tras cambiar de tema. | `masked`, `themedBefore`, `themedAfter`, `previewLight`, `cancelTheme`. Asistente comprobado con pruebas de configuración. Quedan la primera ejecución completa y el cambio de idioma en una misma sesión. |
| Hubs, catálogos y selectores | La rueda sobre PR desplazaba todo el formulario. La paginación permite elegir la PR 61 de 61, el repositorio 61 de 61 y la rama 76 de 76. Escape canceló sin crear el hub. Con HTTP 503 se ocultó el detalle sensible y Reintentar recuperó los resultados sin perder el título. | `prEsPicked`, `branchPicked`, `unavailable`, `recovered`. El catálogo y las issues comparten paginación. Falta su recorrido visual completo. |
| Acciones y confirmaciones | Lanzar y borrar con título largo conservaron el objeto en la cabecera con texto completo al pasar el ratón, Volver y la acción principal. Se cerraron con Escape sin ejecutar. El aviso persistente de actualización queda detrás del diálogo. | `smallLaunch`, `delConfirm`, `safe4`. Quedan por recorrer en pantalla mensajes, memoria, túneles, entrega y cancelación de ejecución. |

- Tab y Enter abrieron el selector de columnas. La apertura por teclado de «Nuevo ticket» produjo un solo diálogo y un solo Escape lo cerró. Espacio lo volvió a abrir desde el botón de origen. Se probó el ciclo en ambos sentidos con 105 controles de fondo en GPUI. El entorno Xwayland no transmitió Mayús de forma fiable con la entrada sintética. Quedan la comprobación física con teclado y panel táctil, el contraste completo, macOS y Windows.
- `npm run test:mods` pasó 270 pruebas sin omisiones con `BOND_APP_BIN` de este worktree. `npm run test:scripts` pasó 248. `just check` pasó en Linux, incluidas 1854 pruebas de GPUI Base. La prueba de restablecimiento del diseño cargaba módulos que hacían lecturas en otro hilo. Se aislaron esos módulos dentro de la prueba temporal y se repitió cinco veces con éxito, conservando las comprobaciones del diseño y del estado en disco.
- Después del ajuste final de temas se repitieron la compilación, las pruebas de módulos y `cargo test --locked -p bond-app -p herdr-shell`. Pasaron 707 pruebas del binario y 743 de la biblioteca, además de las de integración. Los casos ignorados por Rust siguen excluidos. `git diff --check` pasó.
- Capturas y registros temporales locales en `/tmp/bondp4.F0jKJqbk/`. La selección `bond-p4-capturas.zip` reúne 20 capturas. Los registros finales son `ci.log`, `mods7.log`, `scripts.log`, `nativeAll.log` y `repeat.log`.

### Revisión del 22 de diciembre · Ir al ticket

En Weston a 1280 × 820, con dos terminales activas y una API simulada, la segunda visita a «Ir al ticket» cambiaba el lateral y dejaba en primer plano la terminal del supervisor. El cambio `46dc0c9` de bond-app enfoca la terminal del ticket. Si la ejecución carece de terminal, el supervisor conserva la cola y muestra un aviso.

Se comprobó «Ir al ticket» desde el tablero y desde la sesión, además de «Volver al ticket». Las 274 pruebas de módulos pasaron sin omisiones, incluidos los casos de terminal local, remota, oculta y ausente. Las capturas y el registro están en `/tmp/bondp4.F0jKJqbk/supervisor/`. Se simuló la salida de los agentes. Sigue pendiente comprobar la reconexión de un agente real.

## Siguiente paso

Revisar las cuatro fases en la [PR #31](https://github.com/bond-labs-hq/bond-app/pull/31) y completar los recorridos pendientes de la matriz. La aceptación corresponde al usuario. El plan queda abierto hasta esa revisión.
