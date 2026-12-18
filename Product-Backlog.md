# Product Backlog

El inventario maestro, con orden, prioridad, estado, historias y evidencias, se mantiene en [`docs/backlog/product-backlog.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md).

- **Product Owner:** Daniel David (`@ddavid07`).
- **Alcance:** 70 historias y 359 criterios de aceptación únicos, en diez áreas funcionales.

## Estado de las historias

| Situación | Historias | Estado |
| --- | :---: | --- |
| Sprints 1–7 | 34 | Integradas en `main` mediante PR #50. |
| Sprint 8 | 4 | Cerradas e integradas (`#65`–`#74`). |
| Sprint 9 | 4 | Cerradas e integradas (`#75`, `#77`, `#78`). |
| Cortes implementados, historias abiertas | 2 | `HU-024` no puede afirmar rutas accesibles sin datos confirmados; `HU-097` conserva cobertura de auditoría pendiente. |
| Sprints 10–11 | 8 | Incrementos aceptados e integrados; las excepciones nativas constan en sus planes. |
| Sprint 12 | 10 | Incremento aceptado; validación nativa exceptuada conforme al plan. |
| Sprint 13 | 4 | `HU-094` completa; quedan criterios abiertos en `HU-095`, `HU-096` y `HU-098`. |
| Sprint 14 | 1 | `HU-100` aprobada/refinada, prioridad media y orden 54; incremento aceptado con excepción. `HU-095.4` y la comprobación nativa de `HU-100.2` siguen abiertas. |
| Fuera del horizonte actual | 3 | `HU-028`, `HU-078` y `HU-079`. |
| **Total** | **70** | **359 criterios `HU-XXX.n`.** |

## Criterios de estado

- Una historia solo se declara terminada si satisface sus criterios y la [Definición de Terminado](Definición-de-Terminado).
- El cierre de un Sprint no transforma en cumplidos los criterios sin evidencia suficiente.
- Las incidencias, cuentas y evidencias se prueban con Supabase local y datos sintéticos; no representan una operación pública.
- Los límites y riesgos vigentes se consultan en los planes detallados de Sprint y en el [registro de riesgos del repositorio](https://github.com/ddavid07/UniMovil/blob/main/docs/risks/risk-management-plan.md).
