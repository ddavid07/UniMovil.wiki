# Sprint 13 · Resiliencia, accesibilidad y builds reproducibles

- **Estado:** En desarrollo (`HU-094`, `HU-095`, `HU-096`, `HU-098`).
  - **Integrado en `main`:** corte 1 (`HU-094`, `#115`: taxonomía de errores sin trazas, estados diferenciados, conservación de formularios y reintentos idempotentes) y corte 2 (`HU-095`, `#116`: auditoría y correcciones de accesibilidad WCAG 2.2 AA en móvil/web/admin, reflow `320 px` y mejoras en mapa y rutas).
  - **Corte técnico 3 (propuesta ADR-0024, [PR #117](https://github.com/ddavid07/UniMovil/pull/117)):** verificación reproducible de versiones, `.env.example`, gobernanza de workflows, permisos nativos y digests SHA-256 (`npm run build:verify`, `npm run test:scripts`), soporte multi-navegador Chromium/Firefox/WebKit (`npm run test:web:matrix` y job paralelo `web-browser-matrix` en `ci.yml`) y workflow nativo Android Gradle + simulador iOS `macos-latest` (`native-builds.yml`) con generación de evidencia sanitizada sin secretos.
- **Documento detallado:** [`docs/iterations/sprint-13/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-13/README.md).

## Reproducción del corte técnico

En una copia limpia de la rama `build/sprint-13-reproducible-builds-and-workflows`, usa Node 26.13.1 y npm 11.20.0. Ejecuta `npm ci`, `npm run admin:build`, `npm run export:web` y `npm run build:verify -- --require-dist`. Instala los motores con `npx playwright install chromium firefox webkit` y ejecuta `npm run test:web:matrix -- --report tmp/web.json`.

El 13/12/2026 pasaron en Windows las nueve combinaciones de Chromium, Firefox y WebKit con 1280 × 800, 390 × 844 y 320 × 640. Tres exportaciones web con identificadores estables dieron el mismo SHA-256. A 320 px se verificó la parada mediante el listado y queda pendiente el solapamiento del marcador con «Lista». Consulta la [evidencia de builds y navegadores](https://github.com/ddavid07/UniMovil/blob/e80f28d400e8562074da0fdfecaf61d3fbf45512/docs/iterations/sprint-13/build-evidence.md). Las exportaciones JavaScript de Android e iOS no acreditan compilación nativa ni ejecución en dispositivo.

## Alcance pendiente del Sprint

- Implementación de `HU-096` (ayuda/soporte sujeto a canal aprobado) y `HU-098` (notas de versión y conservación de datos al actualizar).
- Verificar los [resultados en GitHub Actions](https://github.com/ddavid07/UniMovil/pull/117/checks) de `web-browser-matrix` (Firefox/WebKit) y `native-builds.yml` (Android Gradle y simulador iOS Xcode), además del recorrido manual de accesibilidad (teclado, TalkBack/VoiceOver).
- Alineación final de guías/riesgos/release notes y aceptación formal del Product Owner (`T9`–`T10`).
