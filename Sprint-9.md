# Sprint 9 · Avisos y restricciones del campus

- **Estado:** En curso (corte parcial de ciclo de vida, permisos, vista administrativa y trazabilidad implementado en rama local; pendiente integración con clientes públicos web/móvil y CI Supabase).
- **Documento detallado:** [`docs/iterations/sprint-09/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-09/README.md).

## Objetivo y alcance

Permitir que gestores y administradores autorizados redacten borradores, previsualicen, programen fechas de vigencia, publiquen, editen y retiren avisos y restricciones oficiales del campus con trazabilidad e historial administrativo, exponiendo al público únicamente los avisos publicados dentro de su ventana de vigencia (`ADR-0019`).

## Historias tratadas

- **HU-016**: zonas restringidas, vigencia temporal y límites de impacto en rutas (`affectsRouting` solo con restricción confirmada, ubicación acotada y nota explícita).
- **HU-057** y **HU-059**: creación de borradores privados, programación por fecha/hora, edición con bloqueo optimista (`expectedRevision`) y retirada con motivo conservando historial.
- **HU-058**: consulta pública filtrada (`GET /notices` y `GET /notices/:publicId`) ordenada por prioridad y última actualización.

## Avance y estado de verificación

- **Contratos, BD, API y `apps/admin` (corte servidor/gestión):** `packages/contracts/src/notices.ts`, migración `0005` (`unimovil.notices`, vista `public_notices` y extensión de auditoría), `NoticesController`/`AdminNoticesController`, vista `NoticesManagementView` en `apps/admin` y pruebas unitarias (`npm run api:test` `34/34`, `npm run admin:test` `9/9`, `npm run admin:build`, `lint` y `typecheck` en verde).
- **Pendiente para cerrar el Sprint:** integrar la vista pública y capa de mapa/rutas en `apps/mobile` y cliente web (`T6`–`T7`), ejecutar `test:local-supabase` en CI/Docker, validar cliente web (`test:web`) / Android y obtener aceptación del Product Owner.
