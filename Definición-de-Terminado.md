# Definición de Terminado (DoD)

La Definición de Terminado compartida del proyecto se mantiene en [`docs/methodology/definition-of-done.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/definition-of-done.md). Complementa los criterios de aceptación específicos de cada historia (`HU-XXX.n`) y se aplica en todos los Sprints.

## Criterios comunes obligatorios

1. **Alcance y criterios:** todos los criterios de aceptación de la historia se cumplen o cualquier limitación abierta queda registrada explícitamente en el backlog y en el Sprint.
2. **Calidad técnica:** código, identificadores y comentarios en inglés; documentación y textos de interfaz en español; formato Prettier (`format:check`), ESLint (`lint`) y TypeScript estricto (`typecheck`) en verde en todos los workspaces afectados.
3. **Pruebas y seguridad:** pruebas unitarias, de contrato o de integración acordes al riesgo, casos negativos de autorización en servidor y ausencia de secretos o datos personales en código, logs o fixtures.
4. **Plataformas y web:**
   - Las funciones públicas mantienen compatibilidad web verificada en la matriz acordada (`ADR-0011`, ampliada en `ADR-0024`): Chromium, Firefox y WebKit en escritorio (`1280 × 800`), ventana estrecha (`390 × 844`) y reflow WCAG (`320 × 640`), con navegación por teclado, ampliación al `200 %` y alternativa textual al mapa; para administración, `npm run test:admin-web`.
   - En móvil, MapLibre requiere development build nativo (Expo Go no sustituye la validación nativa).
   - Un bundle JavaScript (`export:android` / `export:ios`) no equivale a una compilación ni ejecución nativa; desde el Sprint 13 (`ADR-0024`) la CI automatiza la compilación Android y el arranque en simulador iOS, manteniendo excepciones acotadas en los Sprints 13 y 14 por ausencia de recorridos manuales físicos con TalkBack/VoiceOver (`HU-095.4`, parte nativa de `HU-100.2`) e instalación física sobre versión previa (`HU-098.4`).
5. **Trazabilidad y cierre:** historia, Product Backlog, guía de desarrollo, ADRs afectados, matriz de trazabilidad y Sprint correspondiente actualizados en la misma PR o cierre.

## Referencias

- [Definition of Done completa en `main`](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/definition-of-done.md)
- [Metodología de trabajo](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/README.md)
- [Pruebas y Calidad](Pruebas)
