# Definición de Terminado (DoD)

La Definición de Terminado compartida del proyecto se mantiene en [`docs/methodology/definition-of-done.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/definition-of-done.md). Complementa los criterios de aceptación específicos de cada historia (`HU-XXX.n`) y se aplica en todos los Sprints.

## Criterios comunes obligatorios

1. **Alcance y criterios:** todos los criterios de aceptación de la historia se cumplen o cualquier limitación abierta queda registrada explícitamente en el backlog y en el Sprint.
2. **Calidad técnica:** código, identificadores y comentarios en inglés; documentación y textos de interfaz en español; formato Prettier (`format:check`), ESLint (`lint`) y TypeScript estricto (`typecheck`) en verde en todos los workspaces afectados.
3. **Pruebas y seguridad:** pruebas unitarias, de contrato o de integración acordes al riesgo, casos negativos de autorización en servidor y ausencia de secretos o datos personales en código, logs o fixtures.
4. **Plataformas y web:**
   - Las funciones públicas mantienen compatibilidad web verificada en Chromium (`1280 × 800` y `390 × 844`), navegación por teclado y alternativa textual al mapa.
   - En móvil, MapLibre requiere development build nativo (Expo Go no sustituye la validación nativa).
   - Un bundle JavaScript (`export:android` / `export:ios`) no equivale a una compilación ni ejecución nativa; la ausencia de entorno macOS/Xcode para iOS se documenta expresamente como excepción.
5. **Trazabilidad y cierre:** historia, Product Backlog, guía de desarrollo, ADRs afectados, matriz de trazabilidad y Sprint correspondiente actualizados en la misma PR o cierre.

## Referencias

- [Definition of Done completa en `main`](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/definition-of-done.md)
- [Metodología de trabajo](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/README.md)
- [Pruebas y Calidad](Pruebas)
