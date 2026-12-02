# Pruebas y Calidad

El proyecto separa las capas de verificación sin agregar resultados de corredores distintos en una sola cifra. La guía completa y el recorrido de demostración RTF se encuentran en [`docs/validation/testing-and-rtf-demo.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/testing-and-rtf-demo.md).

## Capas automatizadas vigentes

| Capa                              | Comando                                                            | Qué verifica                                                                                                                                                                                                                                                   |
| --------------------------------- | ------------------------------------------------------------------ | -------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Estilo y linting**              | `npm run format:check`, `npm run lint`                             | Prettier sobre código y documentación y reglas ESLint en todo el monorepo.                                                                                                                                                                                     |
| **Tipado estricto**               | `npm run typecheck`                                                | Compilación `tsc --noEmit` en `@unimovil/admin`, `@unimovil/api`, `@unimovil/mobile` y `@unimovil/contracts`.                                                                                                                                                  |
| **Móvil y dominio (Jest)**        | `npm run test:ci`                                                  | 25 suites / 108 pruebas: catálogo, búsqueda, filtros, ubicación, rutas, GTFS (filtro por línea y medianoche), mapa, movilidad, avisos y confirmaciones.                                                                                                        |
| **API (`tsx --test`)**            | `npm run api:test`                                                 | 15 suites / 54 pruebas (`AuthGuard`, `RolesGuard`, `AccountController` baja segura, contratos Zod, máquina de estados `HU-055`, auditoría, `NoticesService`, evidencias/EXIF, catálogo/accesibilidad/salud/cuentas `Sprint 10` y transporte/GTFS `Sprint 11`). |
| **Panel Admin**                   | `npm run admin:test`, `npm run admin:build`                        | Pruebas de lógica administrativa (`incident-admin.spec.ts`, `notices-admin.spec.ts` y `catalog-admin.spec.ts`, 17 pruebas en 5 suites) y build de producción Vite.                                                                                             |
| **Integración Supabase**          | `npm run test:local-supabase`                                      | Pruebas extremo a extremo contra API + Postgres/PostGIS + Auth + Storage local con cuentas sintéticas y roles de gestión.                                                                                                                                      |
| **Compatibilidad y bundles Expo** | `npm run check:expo`, `export:android`, `export:ios`, `export:web` | Consistencia de SDK 58 y exportación JavaScript de plataformas.                                                                                                                                                                                                |
| **Smoke Web Chromium**            | `npm run test:web`                                                 | Recorrido automatizado sobre `apps/mobile/dist/` en `1280 × 800` y `390 × 844` (búsqueda, ruta a pie, línea 44, `/incidents` y `/notices` con salto al marcador).                                                                                              |

## Límites conocidos

- **iOS nativo:** pendiente de entorno macOS/Xcode (`export:ios` solo valida el bundle JS).
- **Navegadores:** la comprobación automática web cubre Chromium; no sustituye pruebas manuales completas en Firefox o Safari.
- **Entorno local:** Auth, Storage y moderación se prueban con Supabase local e identidades sintéticas.

## Referencias

- [Resumen de pruebas y guía RTF en `main`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/testing-and-rtf-demo.md)
- [Matriz de Trazabilidad](Trazabilidad)
- [Workflow de CI](https://github.com/ddavid07/UniMovil/blob/main/.github/workflows/ci.yml)
