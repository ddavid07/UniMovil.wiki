# Sprint 10 · Administración del catálogo y sus permisos

- **Estado:** Sprint cerrado y aceptado por el Product Owner el 02/12/2026 tras integrar las PR #86, #87, #89 y #92; CI incluyó Supabase local y exportaciones. No se ejecutó la validación nativa Android e iOS conservó su excepción previa (excepción Android e iOS registrada en el plan del Sprint).
- **Documento detallado:** [`docs/iterations/sprint-10/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-10/README.md) · [`ADR-0020`](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0020-catalog-accessibility-health-and-account-governance.md).

## Historias tratadas en este corte

- **HU-070** (_Gestionar edificios y lugares_): ciclo explícito borrador / publicación / desactivación lógica con motivo obligatorio, revisión pendiente sin alterar lo publicado (`published_snapshot`), límites cartográficos de Moncloa (`ADR-0008`), bloqueo optimista y conservación referencial.
- **HU-071** (_Gestionar puntos y categorías_): nombres únicos normalizados sin distinguir mayúsculas ni espacios exteriores, icono acompañado de texto obligatorio, orden visible publicado explícitamente y bloqueo transaccional al intentar desactivar categorías con lugares activos (`409 CATEGORY_IN_USE`).
- **HU-073** (_Gestionar accesibilidad_): alta inicial obligatoria en `unknown`, certeza `ADR-0017` (`confirmed` exige evidencia y fuente distinta de `community_osm`), ventanas comprobables en `affected` y degradación automática a `unknown` al vencer la revisión de 90 días.
- **HU-075** (_Consultar el estado de los datos_): vista de conjuntos y registros con `updatedAt`, `checkedAt`, `reviewDueAt` (365d lugares / 90d accesibilidad o fuente menor), filtros por vencimiento/certeza/errores y errores internos ocultos al público.
- **HU-076** (_Gestionar usuarios y roles_): directorio administrativo con indicio mínimo, activación/bloqueo/desactivación con motivo e inhibición inmediata en `RolesGuard` sin borrado físico, y protección transaccional atómica contra retirar o bloquear al último administrador activo (`409 LAST_ADMIN_PROTECTED`).

## Verificación del corte actual

- **Contratos y API:** `packages/contracts/src/{catalog,account-governance,incident-management}.ts`, migración Drizzle `0006`, servicios en `apps/api/src/{catalog,accounts}/`, ampliación e2e en `scripts/test-local-supabase.mjs` y **48 pruebas en 14 suites** (`npm run api:test`).
- **Panel administrativo (`apps/admin`):** secciones **Catálogo**, **Accesibilidad**, **Estado de datos** y **Cuentas y roles** (solo `admin`) con estados de carga, error recuperable, vacío y vista previa pública; **17 pruebas en 5 suites** (`npm run admin:test`) + build Vite (`npm run admin:build`).
- **Cliente móvil y web (`apps/mobile`):** **108 pruebas en 25 suites** (`npm run test:ci`) y `npm run test:web` en Chromium (`1280 × 800` y `390 × 844`).
- **Verificación del incremento:** la PR #92 pasó los checks requeridos, incluido Supabase local y exportaciones. Los resultados detallados y la excepción Android e iOS están en el [plan y cierre del Sprint 10](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-10/README.md).
