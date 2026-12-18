# Sprint 12 · Preferencias, rutas guardadas, enlaces compartidos y permisos

- **Estado:** Cerrado y aceptado el 12/12/2026 mediante merge commit de la [PR #109](https://github.com/ddavid07/UniMovil/pull/109). Pasaron los checks requeridos, incluida la integración local con Supabase. No se ejecutó validación nativa Android/iOS; la excepción y el riesgo residual constan en el plan del Sprint. Decisiones: [ADR-0022](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0022-personal-data-isolation-sync-and-deletion.md) y [ADR-0023](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0023-in-app-notifications-and-local-presentation.md). Los cortes implementados fueron:
  - **PR 1 (`feat/sprint-12-personal-data-isolation`):** aislamiento RLS por propietario, sincronización con revisión optimista (`expectedRevision`), rutas habituales guardadas, historial con opt-out y poda (`30`), resumen personal (`GET /api/me/personal-data`), cascada en `DELETE /api/me` y enlaces públicos `v=1`.
  - **PR 2 (`feat/sprint-12-mobile-web-preferences-links-i18n`):** preferencias persistentes/anónimas, gestión de rutas guardadas e historial, enlaces compartibles `v=1` con recálculo y aviso por extremo retirado, catálogo `es`/`en` con paridad verificada, unidades métricas/imperiales, formato `24h`/`12h` y estados separados de permisos de ubicación y notificaciones.
- **Documento detallado:** [`docs/iterations/sprint-12/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-12/README.md).

## Evidencia y límites del cierre

- `HU-064` usa buzón privado y notificaciones locales/de primer plano; no se adoptó push remoto ni entrega en segundo plano.
- La validación nativa Android/iOS no se ejecutó y la excepción queda limitada a este Sprint.
- **Verificación ejecutada en el cierre (`PR #109`):** `npm run api:test` (`20 suites / 77 pruebas`), `npm run admin:test` (`7 suites / 22 pruebas`), `npm run test:ci` (`32 suites / 138 pruebas`), `npm run check:expo`, `npm run lint`, `npm run typecheck`, `export:android`, `export:ios`, `export:web`, `npm run test:local-supabase` y `npm run test:web` en Chromium (`1280 × 800` y `390 × 844`).
