# Matriz de Trazabilidad

La matriz completa de las **69 historias de usuario (`HU-001`–`HU-099`)** y sus **344 criterios `HU-XXX.n`** se mantiene en [`docs/validation/traceability.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/traceability.md).

## Resumen de cobertura actual

| Situación funcional                               | Historias | Cobertura principal                                                                                                                     |
| ------------------------------------------------- | :-------: | --------------------------------------------------------------------------------------------------------------------------------------- |
| **Implementadas Sprints 1–7**                     |    34     | Cubiertas con suites Jest, API, integración Supabase local, Chromium y validación Android API 36.                                       |
| **Corte implementado, abiertas**                  |     2     | `HU-024` (corte seguro sin ruta accesible confirmada) y `HU-092` (aviso previo y permisos; preferencias persistentes en Sprint 12).     |
| **Integrados en `main` en Sprint 8**              |     5     | `HU-054`, `HU-055`, `HU-056`, `HU-077` y `HU-097` (corte incidencias; pend. nativa Android y revisión PO).                              |
| **Cerrados en `main` en Sprint 9**                |     4     | `HU-016`, `HU-057`, `HU-058`, `HU-059` (integrados en `#75`, `#77`, `#78`; acciones de RTF con Grupo 6 cubiertas).                      |
| **Propuestas Sprints 10–13 y fuera de horizonte** |    24     | Administración de catálogo/transporte, personalización y calidad transversal (`HU-028`, `HU-078`, `HU-079` fuera del horizonte actual). |

## Trazabilidad por capas

- **Requisitos:** `docs/requirements/user-stories/*.md` (`HU-XXX` y `HU-XXX.n`).
- **Decisiones técnicas:** 19 ADRs en [`docs/adr/`](https://github.com/ddavid07/UniMovil/tree/main/docs/adr).
- **Código y contratos:** `packages/contracts/`, `apps/api/`, `apps/admin/` y `apps/mobile/`.
- **Evidencias de prueba:** `apps/mobile/src/**/*.test.*`, `apps/api/test/*.spec.ts`, `apps/admin/test/*.spec.ts`, `scripts/test-local-supabase.mjs` y `scripts/test-web.mjs`.

Ver tabla detallada historia por historia en [`docs/validation/traceability.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/traceability.md).
