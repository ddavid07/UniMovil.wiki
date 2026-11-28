# Product Backlog

El inventario maestro con la ordenación completa, prioridades, puntos y evidencias se mantiene en [`docs/backlog/product-backlog.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md).

- **Product Owner:** Daniel David (`@ddavid07`)
- **Alcance total:** **69 historias de usuario** y **344 criterios de aceptación (`HU-XXX.n`)**, agrupados en 9 áreas funcionales.

## Estado global del backlog

| Grupo de historias                       | Cantidad | Situación actual                                                                                                                                                                     | Referencia                                                                                                  |
| ---------------------------------------- | :------: | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------ | ----------------------------------------------------------------------------------------------------------- |
| **Sprints 1–7 completados en `main`**    |    34    | Implementadas con evidencia local/CI (`HU-001`–`006`, `HU-010`–`015`, `HU-020`–`023`, `HU-025`–`027`, `HU-040`–`045`, `HU-050`–`053`, `HU-060`, `HU-090`–`091`, `HU-093`, `HU-099`). | [Sprints 1–7](Sprints)                                                                                      |
| **Corte implementado, historia abierta** |    2     | `HU-024` (ruta accesible pendiente de datos confirmados) y `HU-092` (preferencias persistentes pendientes).                                                                          | [Product Backlog en `main`](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md) |
| **Sprint 8 (integrado en `main`)**       |    5     | `HU-054`, `HU-055`, `HU-056`, `HU-077` y `HU-097` (`PR #65`–`#74`; pendientes nativa Android y revisión PO).                                                                         | [Sprint 8](Sprint-8)                                                                                        |
| **Sprint 9 (en curso)**                  |    4     | `HU-016`, `HU-057`, `HU-058` y `HU-059` (corte servidor/`apps/admin` en rama; pendientes clientes público web/móvil y CI Supabase).                                                  | [Sprint 9](Sprint-9)                                                                                        |
| **Propuestas para Sprints 10–13**        |    21    | Administración del catálogo (`10`), transporte e importadores (`11`), personalización y notificaciones (`12`), resiliencia y versión (`13`).                                         | [Planes futuros](Sprints)                                                                                   |
| **Fuera del horizonte actual**           |    3     | `HU-028` (tiempo real sin API autorizada), `HU-078` (estadísticas agregadas) y `HU-079` (exportación de informes).                                                                   | [Backlog](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md)                   |

## Criterios de honestidad del backlog

- Una historia solo se declara terminada cuando satisface todos sus criterios y la [Definición de Terminado](Definición-de-Terminado).
- Las incidencias, cuentas y evidencias operan actualmente contra **Supabase local** con datos sintéticos; no se presenta como servicio público en producción.
- La validación nativa iOS permanece registrada como excepción aceptada por ausencia de macOS/Xcode.
