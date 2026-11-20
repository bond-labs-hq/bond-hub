---
id: "2026-11-20-d-t-los-items-de-menu-que-abren-dialogo-no-cierran-antes-el-overlay-del-menu"
title: "D-T: los ítems de menú que abren diálogo no cierran antes el overlay del menú"
status: "accepted"
date: "2026-11-20"
decided_by: "agent:pi"
accepted_by: "El usuario confirmó la reproducción («se queda en comprobando la credencial») y la solución en caliente: «vale»."
accepted_via: "user"
supersedes: ""
superseded_by: ""
links:
  - "branch: main"
  - "head: cf4d45a"
---


## Context

Todos los diálogos abiertos desde el menú «⋯» de una tarjeta (Borrar, Lanzar, Cancelar, Entregar…) nacían zombis: congelados en su primer render («Comprobando…»), con spawns async muertos e incapaces de responder a clics o Esc. El handler del ítem hacía closeOverlay(menú) + openOverlay(diálogo) en el mismo clic, y la cancelación del contexto async del mod al cerrar el menú mataba el spawn del diálogo nuevo.

## Decision

En renderCardMenu de bond-board, los ítems que abren un overlay de diálogo pasan keep=true a item() y NO llaman closeOverlay: el openOverlay del diálogo reemplaza el slot del menú directamente. Los ítems sin overlay (Abrir sesión, Shell, Copiar, Abrir PR) siguen cerrando el menú.

## Rejected alternatives

Cerrar el menú y diferir el openOverlay al siguiente tick (frágil, sin temporizador fiable en el sandbox del mod); aparcar la señal en setShared y que el tablero abra el diálogo (añade retardo de poll de 3 s).
