# Pruebas y Calidad

El proyecto separa las capas de verificación sin agregar resultados de corredores distintos en una sola cifra. La guía completa y el recorrido de demostración RTF se encuentran en [`docs/validation/testing-and-rtf-demo.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/testing-and-rtf-demo.md).

## Capas automatizadas vigentes

| Capa                              | Comando                                                            | Qué verifica                                                                                                                                                                                                                                                                                |
| --------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Estilo y linting**              | `npm run format:check`, `npm run lint`                             | Prettier sobre código y documentación y reglas ESLint en todo el monorepo.                                                                                                                                                                                                                  |
| **Tipado estricto**               | `npm run typecheck`                                                | Compilación `tsc --noEmit` en `@unimovil/admin`, `@unimovil/api`, `@unimovil/mobile` y `@unimovil/contracts`.                                                                                                                                                                               |
| **Móvil y dominio (Jest)**        | `npm run test:ci`                                                  | 44 suites / 230 pruebas Jest en `apps/mobile`: dominio, catálogo, accesibilidad WCAG AA, auditoría de suelo tipográfico `>= 12 px`, primitivos UI, búsqueda, filtros, ubicación, rutas, transporte GTFS/manual, mapa, movilidad, avisos, incidencias y seguimiento, cuenta/recuperación/retorno, ayuda/versión, preferencias/sincronización, enlaces `v=1`, paridad i18n `es`/`en` y notificaciones. |
| **API (`tsx --test`)**            | `npm run api:test`                                                 | 19 archivos / 23 suites (104 pruebas): cuentas, personalización, notificaciones, contratos Zod, errores HTTP, migraciones sin pérdida de datos, avisos, catálogo, RBAC (`AuthGuard`, `RolesGuard`), máquina de estados `HU-055`, auditoría, evidencias/EXIF, GTFS, importación y controladores de transporte. |
| **Panel Admin**                   | `npm run admin:test`, `npm run admin:build`                        | 6 archivos / 7 suites (27 pruebas: `incident-admin.spec.ts`, `notices-admin.spec.ts`, `catalog-admin.spec.ts`, `transit-admin.spec.ts`, `resilience.spec.ts` y `accessibility-audit.spec.ts`) y build de producción Vite. |
| **Smoke web Admin**               | `npm run test:admin-web`                                           | Recorre la compilación de `apps/admin` en Chromium (`1280 × 800`, `390 × 844` y `320 × 640`) simulando los roles `admin`, `manager` y `user`, verificando navegación por teclado, salto al contenido, visibilidad por rol y texto al `200 %`. |
| **Integración Supabase**          | `npm run test:local-supabase`                                      | Pruebas extremo a extremo contra API + Postgres/PostGIS + Auth + Storage local con cuentas sintéticas y roles de gestión. |
| **Scripts y builds**              | `npm run test:scripts`, `npm run build:verify`                     | 4 archivos / 14 pruebas `node --test` (`reproducible-build.spec.mjs`, `design-tokens.spec.mjs`, `web-matrix.spec.mjs` y `native-evidence.spec.mjs`) sobre reproducibilidad, gobernanza SHA-pinned en `.github/workflows`, `.env.example`, permisos nativos, suelo tipográfico `>= 12 px` y hashes SHA-256 de `dist/`. |
| **Compatibilidad y bundles Expo** | `npm run check:expo`, `export:android`, `export:ios`, `export:web` | Consistencia de SDK 58 y exportación JavaScript de plataformas.                                                                                                                                                                                                                             |
| **Smoke Web y matriz**            | `npm run test:web` · `npm run test:web:matrix`                     | Recorrido automatizado sobre `apps/mobile/dist/` en `1280 × 800`, `390 × 844` y `320 × 640` en Chromium y, mediante el job paralelo `web-browser-matrix` (`ADR-0024`), en Firefox y WebKit.                                                                                                 |
| **Builds nativos CI**             | `.github/workflows/native-builds.yml`                              | Prebuild limpio + Gradle debug APK (`ubuntu-latest`) y prebuild limpio + CocoaPods + `xcodebuild` para simulador iOS (`macos-latest`) con evidencia sanitizada (`ADR-0024`).                                                                                                                |

## Verificación del [Sprint 14](Sprint-14)

El cliente público usa `npm run test:web:matrix`. Tras `npm run admin:build`, la orden `npm run test:admin-web` verifica la navegación administrativa en Chromium con sesiones simuladas. El control de permisos en el servidor se verifica por separado.

En la [PR #133](https://github.com/ddavid07/UniMovil/pull/133) se verificaron localmente 208 pruebas de Jest, nueve combinaciones de navegador y ventana y el recorrido de teclado con zoom real al 200 % en Chromium. La [PR #134](https://github.com/ddavid07/UniMovil/pull/134) pasó CI, la matriz Firefox/WebKit y builds limpios Android/iOS; también añadió una regresión para pulsar directamente el marcador de Isaac Peral en ventanas estrechas. Consulta las [pruebas, capturas y pasos de reproducción](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/verification.md).

En la revisión de `dce6df8` tras #140 se comprobaron las [ejecuciones de calidad, navegadores y compilaciones](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/verification.md#evidencia-del-incremento-integrado). Se generó el APK Android y la aplicación se instaló y arrancó en el simulador de iPhone. El PO aceptó el Sprint 14 el 18/12/2026 con excepción limitada: siguen pendientes los [recorridos con TalkBack y VoiceOver](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/verification.md#recorrido-nativo-pendiente) y la inspección nativa de legibilidad/paridad del mapa. Los estados «Sin ejecutar» se mantienen hasta disponer de pruebas en dispositivos físicos.

## Límites conocidos

- **Validación del [Sprint 13](Sprint-13)**. En la [PR #117](https://github.com/ddavid07/UniMovil/pull/117) pasaron la matriz web, los builds de Android e iOS y el arranque en simulador iOS. Siguen pendientes los recorridos con TalkBack y VoiceOver en dispositivos. Las excepciones de los Sprints 10–13 están limitadas y documentadas en cada cierre.
- **Entorno local:** Auth, Storage y moderación se prueban con Supabase local e identidades sintéticas.

## Referencias

- [Resumen de pruebas y guía RTF en `main`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/testing-and-rtf-demo.md)
- [Matriz de Trazabilidad](Trazabilidad)
- [Workflow principal de CI](https://github.com/ddavid07/UniMovil/blob/main/.github/workflows/ci.yml)
- [Seguimiento de builds nativos y matriz web](Sprint-13)
