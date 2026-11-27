# Sprint 8 · Gestión de incidencias y auditoría

- **Estado:** En curso (`#65`, `#66` integradas en `main`; rama `feat/HU-055-056-mobile-incident-status` para `T6`).
- **Documento detallado:** [`docs/iterations/sprint-08/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-08/README.md).

## Objetivo y alcance

Completar el ciclo de moderación y trazabilidad de incidencias: roles verificados en servidor (`user`, `manager`, `admin`), máquina de estados (`received` → `under_review` → `in_progress` → `resolved` / `closed`), publicación explícita separada del estado operativo, auditoría de solo lectura sin secretos, aplicación administrativa separada (`apps/admin` en React/Vite) y seguimiento/confirmaciones para la persona usuaria en móvil y web (`T6`).

## Historias tratadas

- **HU-054** y **HU-055**: cola filtrable, clasificación, asignación, transiciones válidas, historial y respuesta visible al informante.
- **HU-056**: confirmaciones privadas de vigencia (`still_active` / `resolved`) con caducidad de 30 días y consulta agregada en gestión.
- **HU-077** y **HU-097**: consulta administrativa de auditoría y primer corte de trazabilidad de cambios relevantes.

## Avance y estado de verificación

- **API, BD y `apps/admin` (`PR #66`):** `RolesGuard`, migración `0004`, `IncidentManagementService`, `IncidentAuditService`, panel `apps/admin`, 24 pruebas API (`npm run api:test`) y 5 pruebas admin (`npm run admin:test`) integrados en `main`.
- **Cliente móvil y web (`T6`, `feat/HU-055-056-mobile-incident-status`):** detalle propio con historial/respuesta al informante sin notas internas y confirmaciones públicas/propias con 5 pruebas nuevas en `IncidentsScreen.test.tsx` (en fase de integración).
- **Pendiente de cierre (`T8`/`T9`):** ejecución integrada en CI (`test:local-supabase`, `test:web`), validación manual en Android y confirmación de cierre con Product Owner.
