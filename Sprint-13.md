# Sprint 13 · Resiliencia, accesibilidad y builds reproducibles

- **Estado:** En desarrollo (`HU-094`, `HU-095`, `HU-096`, `HU-098`).
  - **Integrado en `main`:** corte 1 (`HU-094`, `#115`: taxonomía de errores sin trazas, estados diferenciados, conservación de formularios y reintentos idempotentes) y corte 2 (`HU-095`, `#116`: auditoría y correcciones de accesibilidad WCAG 2.2 AA en móvil/web/admin, reflow `320 px` y mejoras en mapa y rutas).
  - **Corte técnico 3**. Builds reproducibles, matriz web y verificación nativa (propuesta ADR-0024).
- **Documento detallado:** [`docs/iterations/sprint-13/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-13/README.md).

## Resultados de GitHub Actions

El 13/12/2026 se integró la [PR #117](https://github.com/ddavid07/UniMovil/pull/117) en `main` como [`8250841`](https://github.com/ddavid07/UniMovil/commit/825084100061b7e329171f7815217d9ba5ca5ad3). Las ejecuciones siguientes corresponden a la revisión `e80f28d` de la PR.

- **[CI web](https://github.com/ddavid07/UniMovil/actions/runs/49144283715)**. Pasaron la comparación de dos exportaciones web y los recorridos de Chromium, Firefox y WebKit en los tres tamaños. GitHub registró los artefactos `ci-web-build-evidence` y `ci-browser-matrix-evidence`.
- **[Builds nativos](https://github.com/ddavid07/UniMovil/actions/runs/49144283591)**. Gradle generó el APK debug de Android. Xcode compiló la aplicación Release para el simulador iOS y `simctl` la instaló y lanzó correctamente. Pasaron las comprobaciones de permisos y la recogida de evidencias. GitHub registró `android-native-build-evidence` e `ios-simulator-build-evidence`.

Los workflows conservan los informes durante 14 días. La compilación de Android no prueba el arranque del APK. El lanzamiento en iOS no acredita un recorrido funcional completo.

## Reproducción del corte técnico

En una copia limpia del commit `8250841`, usa Node 26.13.1 y npm 11.20.0. Ejecuta `npm ci`, `npm run admin:build`, `npm run export:web` y `npm run build:verify -- --require-dist`. Instala los motores con `npx playwright install chromium firefox webkit` y ejecuta `npm run test:web:matrix -- --report tmp/web.json`.

El 13/12/2026 pasaron en Windows las nueve combinaciones de Chromium, Firefox y WebKit con 1280 × 800, 390 × 844 y 320 × 640. Tres exportaciones web con identificadores estables dieron el mismo SHA-256. A 320 px se verificó la parada mediante el listado y queda pendiente el solapamiento del marcador con «Lista». Consulta la [evidencia de builds y navegadores](https://github.com/ddavid07/UniMovil/blob/04a0549448f8d8468bb4f52c9628e025cd4bb5f2/docs/iterations/sprint-13/build-evidence.md). Las exportaciones JavaScript de Android e iOS no acreditan compilación nativa ni ejecución en dispositivo.

## Alcance pendiente del Sprint

- Implementación de `HU-096` (ayuda/soporte sujeto a canal aprobado) y `HU-098` (notas de versión y conservación de datos al actualizar).
- Registrar los recorridos interactivos en Android e iOS y las pruebas manuales de teclado, TalkBack y VoiceOver.
- Alineación final de guías/riesgos/release notes y aceptación formal del Product Owner (`T9`–`T10`).
