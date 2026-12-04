# Sprint 12 · Preferencias, rutas guardadas, enlaces compartidos y permisos

- **Estado:** En desarrollo (`HU-007`, `HU-017`, `HU-029`, `HU-061`–`HU-063`, `HU-065`, `HU-066`, `HU-092`, `HU-093`). Completados los dos primeros cortes de `Developers` ([ADR-0022](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0022-personal-data-isolation-sync-and-deletion.md)):
  - **PR 1 (`feat/sprint-12-personal-data-isolation`):** aislamiento RLS por propietario, sincronización con revisión optimista (`expectedRevision`), rutas habituales guardadas, historial con opt-out y poda (`30`), resumen personal (`GET /api/me/personal-data`), cascada en `DELETE /api/me` y enlaces públicos `v=1`.
  - **PR 2 (`feat/sprint-12-mobile-web-preferences-links-i18n`):** preferencias persistentes/anónimas, gestión de rutas guardadas e historial, enlaces compartibles `v=1` con recálculo y aviso por extremo retirado, catálogo `es`/`en` con paridad verificada, unidades métricas/imperiales, formato `24h`/`12h` y estados separados de permisos de ubicación y notificaciones.
- **Documento detallado:** [`docs/iterations/sprint-12/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-12/README.md).

## Alcance pendiente del Sprint

- Decisión ADR y entrega push (`T4`/`HU-064`).
- Ejecución de `test:local-supabase` en CI Docker, validación nativa Android/iOS (`T9`) y aceptación formal del Product Owner (`T10`).
- **Verificación ejecutada:** `npm run api:test` (`19 suites / 70 pruebas`), `npm run admin:test` (`7 suites / 22 pruebas`), `npm run test:ci` (`29 suites / 131 pruebas`), `npm run check:expo`, `npm run lint`, `npm run typecheck`, `export:android`, `export:ios`, `export:web` y `npm run test:web` en Chromium (`1280 × 800` y `390 × 844`).
