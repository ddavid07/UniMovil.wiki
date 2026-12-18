# Sprint 11 · Transporte, importación GTFS y salud de fuentes

- **Estado:** Cerrado y aceptado el 12/12/2026. Las PR #97–#100 integraron API, importador GTFS, administración, clientes y QA; CI de #100 pasó Supabase local. No se hicieron pruebas nativas Android/iOS y la excepción está registrada en el plan del Sprint.
- **Documento detallado:** [`docs/iterations/sprint-11/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-11/README.md).

## Alcance cubierto

- **PR 1 · Contratos, esquema SQL (`0007`) y API (`feat/sprint-11-gtfs-staging-api`):**
  - `packages/contracts/src/transit-admin.ts`: esquemas Zod para paradas/líneas manuales, desactivación local con motivo, vista previa/aplicación GTFS y evaluación `evaluateGtfsServiceValidity` (`valid`, `outdated`, `unknown`).
  - `apps/api/drizzle/0007_transit_management_and_gtfs_imports.sql`: tablas `transit_import_runs`, `transit_active_snapshot`, `transit_stops`, `transit_lines`, vistas `public_transit_stops`/`public_transit_lines` (`security_barrier`), auditoría y permisos de mínimo privilegio.
  - `apps/api/src/transit/`: lector ZIP defensivo sin dependencias extra (`gtfs-zip.ts`), validador GTFS Schedule por fila/campo (`gtfs-validator.ts`), staging/reconciliación atómica idempotente por SHA-256 (`transit-import.service.ts`) y gestión manual con protección `GTFS_IMMUTABLE_SOURCE` (`transit-management.service.ts`).
- **PR 2 · Control explicable en `apps/admin` (`#98`, `feat/sprint-11-admin-transit-import`):**
  - `apps/admin/src/components/GtfsImportPanel.tsx`, `TransitEntitiesPanel.tsx` y `TransitManagementView.tsx`: carga manual de `.zip`, vista previa explicable (alcance, SHA-256, intervalo, advertencias/errores accionables y bloqueo ante errores o duplicados), historial de fallos/reintentos, salud con las 4 fechas separadas y gestión manual + desactivación local persistente.
- **PR 3 · Consumo público móvil y web (`#99`):**
  - `repository.ts`, `transit.ts`, `TransitPanel.tsx`, `RoutePlanner.tsx` y `CampusScreen.tsx`: consulta de `GET /api/transit/dataset` con respaldo `Modo A`, exposición de las 4 fechas, distinción manual (`Provisional`/`Confirmado`) frente a `EMT Madrid`, avisos `outdated`/`unknown` y exclusión de entidades desactivadas.
- **PR 4 · QA, RBAC e integración (`#100`):**
  - Pruebas de controlador/RBAC, rechazo de ZIP/CSV hostiles, preservación del snapshot ante error, integración extremo a extremo en `test:local-supabase` y smoke web en Chromium (`1280 × 800` y `390 × 844`).
- **Verificación de cierre (`PR #100`):** `npm run api:test` (`63 pruebas`), `npm run admin:test` (`22 pruebas`), `npm run admin:build`, `npm run test:ci` (`120 pruebas`), `npm run test:local-supabase`, `npm run test:web`, `npm run lint` y `npm run typecheck`.
