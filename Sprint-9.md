# Sprint 9 · Avisos y restricciones del campus

- **Estado:** Cerrado y aceptado por el Product Owner el 30/11/2026 (PRs `#75`, `#77`, `#78`; correcciones RTF en `#82` y `#91`).
- **Documento detallado:** [`docs/iterations/sprint-09/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-09/README.md).

## Objetivo y alcance

Permitir que gestores y administradores autorizados redacten borradores, previsualicen, programen fechas de vigencia, publiquen, editen y retiren avisos y restricciones oficiales del campus con trazabilidad e historial administrativo (`apps/admin` + `apps/api`), mientras el público consulta los avisos vigentes en `/notices` y recibe alertas accesibles sobre rutas afectadas (`RoutePlanner`, `ADR-0019`).

## Historias tratadas

- **HU-016**: zonas restringidas, vigencia temporal, alerta en `RoutePlanner` y límites de impacto en rutas (`affectsRouting` solo con restricción confirmada, ubicación acotada y nota explícita).
- **HU-057** y **HU-059**: creación de borradores privados, programación por fecha/hora, edición con bloqueo optimista (`expectedRevision`), selección asíncrona segura, preservación de segundos y retirada con motivo conservando historial.
- **HU-058**: consulta pública filtrada (`GET /notices`, `GET /notices/:publicId` y pantalla `/notices` ordenada por prioridad y última actualización).

## Verificación integrada

- **Contratos, BD, API y `apps/admin` (`PR #75`):** `packages/contracts/src/notices.ts`, migración `0005`, `NoticesController`/`AdminNoticesController`, vista `NoticesManagementView` y auditoría en `unimovil.incident_audit_events`.
- **Cliente público y rutas (`PR #78`, `PR #77`):** pantalla `/notices`, enlace en `CampusScreen`, banner en `RoutePlanner` y correcciones de filtrado/medianoche GTFS.
- **Pruebas de cierre del Sprint:** `npm run test:ci` (`23 suites / 92 pruebas`), `npm run api:test` (`12 suites / 36 pruebas`), `npm run admin:test` (`4 suites / 11 pruebas`), `npm run admin:build`, `npm run lint`, `npm run typecheck`, `npm run test:web` y `npm run test:local-supabase` (pendiente validación nativa iOS por ausencia de macOS/Xcode).
- **Retrospectiva y RTF (`30/11/2026`):** sin registro de retrospectiva contemporánea para Sprint 9 (`M-02`); la mejora de checklist de cierre queda pendiente de aplicación y evaluación en la siguiente retrospectiva celebrada según el [acta RTF del Grupo 6](https://github.com/ddavid07/UniMovil/blob/main/docs/meetings/2026-11-30-rtf-unimovil-grupo-6.md).
