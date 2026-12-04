# Sprint 11 · Transporte, importación GTFS y salud de fuentes

- **Estado:** Cortes técnicos integrados en `main` (`#97` [ADR-0021](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0021-transit-management-and-gtfs-import.md) + API GTFS/transporte, `#98` módulo administrativo en `apps/admin`, `#99` consumo público móvil/web `T7` y `#100` pruebas QA/RBAC/e2e `T8`); pendientes `test:local-supabase` en CI Docker, validación nativa y cierre formal PO (`T9`).
- **Documento detallado:** [`docs/iterations/sprint-11/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-11/README.md).

## Alcance cubierto

- **PR 1 · Contratos, esquema SQL (`0007`) y API (`feat/sprint-11-gtfs-staging-api`):**
  - `packages/contracts/src/transit-admin.ts`: esquemas Zod para paradas/líneas manuales, desactivación local con motivo, vista previa/aplicación GTFS y evaluación `evaluateGtfsServiceValidity` (`valid`, `outdated`, `unknown`).
  - `apps/api/drizzle/0007_transit_management_and_gtfs_imports.sql`: tablas `transit_import_runs`, `transit_active_snapshot`, `transit_stops`, `transit_lines`, vistas `public_transit_stops`/`public_transit_lines` (`security_barrier`), auditoría y permisos de mínimo privilegio.
  - `apps/api/src/transit/`: lector ZIP defensivo sin dependencias extra (`gtfs-zip.ts`), validador GTFS Schedule por fila/campo (`gtfs-validator.ts`), staging/reconciliación atómica idempotente por SHA-256 (`transit-import.service.ts`) y gestión manual con protección `GTFS_IMMUTABLE_SOURCE` (`transit-management.service.ts`).
- **PR 2 · Control explicable en `apps/admin` (`feat/sprint-11-admin-transit-import`):**
  - `apps/admin/src/components/GtfsImportPanel.tsx`, `TransitEntitiesPanel.tsx` y `TransitManagementView.tsx`: carga manual de `.zip`, vista previa explicable (alcance, SHA-256, intervalo, advertencias/errores accionables y bloqueo ante errores o duplicados), historial de fallos/reintentos, salud con las 4 fechas separadas y gestión manual + desactivación local persistente.
- **Verificación ejecutada:** `npm run api:test` (`15 suites / 54 pruebas`), `npm run admin:test` (`7 suites / 22 pruebas`), `npm run admin:build`, `npm run test:ci` (`25 suites / 115 pruebas`), `npm run lint` y `npm run typecheck`.
