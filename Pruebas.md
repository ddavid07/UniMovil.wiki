# Pruebas y Calidad

El proyecto separa las capas de verificación sin agregar resultados de corredores distintos en una sola cifra. La guía completa y el recorrido de demostración RTF se encuentran en [`docs/validation/testing-and-rtf-demo.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/validation/testing-and-rtf-demo.md).

## Capas automatizadas vigentes

| Capa                              | Comando                                                            | Qué verifica                                                                                                                                                                                                                                                                                |
| --------------------------------- | ------------------------------------------------------------------ | ------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **Estilo y linting**              | `npm run format:check`, `npm run lint`                             | Prettier sobre código y documentación y reglas ESLint en todo el monorepo.                                                                                                                                                                                                                  |
| **Tipado estricto**               | `npm run typecheck`                                                | Compilación `tsc --noEmit` en `@unimovil/admin`, `@unimovil/api`, `@unimovil/mobile` y `@unimovil/contracts`.                                                                                                                                                                               |
| **Móvil y dominio (Jest)**        | `npm run test:ci`                                                  | 40 suites / 208 pruebas: catálogo, búsqueda, filtros, ubicación, rutas, GTFS, mapa, movilidad, avisos, confirmaciones, preferencias/sincronización, enlaces `v=1`, paridad i18n `es`/`en` y permisos (`Sprint 12`).                                                                         |
| **API (`tsx --test`)**            | `npm run api:test`                                                 | 22 suites / 102 pruebas (`AuthGuard`, `RolesGuard`, `AccountController` baja segura, `PersonalizationService`/`Controller` `Sprint 12`, contratos Zod, máquina de estados `HU-055`, auditoría, `NoticesService`, evidencias/EXIF, catálogo/roles `Sprint 10` y transporte/GTFS `Sprint 11`). |
| **Panel Admin**                   | `npm run admin:test`, `npm run admin:build`                        | Pruebas de lógica administrativa (`incident-admin.spec.ts`, `notices-admin.spec.ts`, `catalog-admin.spec.ts` y `transit-admin.spec.ts`, 26 pruebas en 7 suites) y build de producción Vite.                                                                                                 |
| **Integración Supabase**          | `npm run test:local-supabase`                                      | Pruebas extremo a extremo contra API + Postgres/PostGIS + Auth + Storage local con cuentas sintéticas y roles de gestión.                                                                                                                                                                   |
| **Scripts y builds**              | `npm run test:scripts`, `npm run build:verify`                     | Pruebas `node --test` de reproducibilidad, gobernanza SHA-pinned en `.github/workflows`, plantilla `.env.example`, permisos nativos y hashes SHA-256 de `dist/`.                                                                                                                            |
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
