# Matriz de Trazabilidad

La matriz completa de las **69 historias de usuario (`HU-001`–`HU-099`)** y sus **354 criterios `HU-XXX.n`** se mantiene en [`docs/validation/traceability.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/traceability.md).

## Resumen de cobertura actual

| Situación funcional                               | Historias | Cobertura principal                                                                                                                                      |
| ------------------------------------------------- | :-------: | -------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Implementadas Sprints 1–7**                     |    34     | Cubiertas con suites Jest, API, integración Supabase local, Chromium y validación Android API 36.                                                        |
| **Corte implementado, abiertas**                  |     3     | `HU-024` (sin ruta accesible), `HU-092` (sin preferencias persistentes) y `HU-097` (auditoría de incidencias, avisos y corte inicial de catálogo/roles). |
| **Cerrados en `main` en Sprint 8**                |     4     | `HU-054`, `HU-055`, `HU-056` y `HU-077` (`PR #65`–`#74`, aceptados por PO el `30/11/2026`).                                                              |
| **Cerrados en `main` en Sprint 9**                |     4     | `HU-016`, `HU-057`, `HU-058`, `HU-059` (integrados en `#75`, `#77`, `#78`).                                                                              |
| **Corte API/Admin Sprint 10 (en curso)**          |     5     | `HU-070`, `HU-071`, `HU-073`, `HU-075`, `HU-076` (contratos, migración `0006`, API y `apps/admin`; pendiente `T5` móvil/web y CI).                       |
| **Propuestas Sprints 11–13 y fuera de horizonte** |    19     | Transporte e importadores, personalización y calidad transversal (`HU-028`, `HU-078`, `HU-079` fuera del horizonte actual).                              |

## Trazabilidad por capas

- **Requisitos:** `docs/requirements/user-stories/*.md` (`HU-XXX` y `HU-XXX.n`).
- **Decisiones técnicas:** 20 ADRs en [`docs/adr/`](https://github.com/ddavid07/UniMovil/tree/main/docs/adr).
- **Código y contratos:** `packages/contracts/`, `apps/api/`, `apps/admin/` y `apps/mobile/`.
- **Evidencias de prueba:** `apps/mobile/src/**/*.test.*`, `apps/api/test/*.spec.ts`, `apps/admin/test/*.spec.ts`, `scripts/test-local-supabase.mjs` y `scripts/test-web.mjs`.

Ver tabla detallada historia por historia en [`docs/validation/traceability.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/traceability.md).
