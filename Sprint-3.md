# Sprint 3 · Cliente público web, cercanía y rutas peatonales

- **Estado:** Cerrado (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-03/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-03/README.md).

## Objetivo y alcance

Abrir el cliente público en navegador web mediante Expo Web y Leaflet ([ADR-0010](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0010-public-web-client.md) y [ADR-0011](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0011-public-web-client-and-map-renderer.md)), añadir la consulta de servicios cercanos por distancia estimada y habilitar el cálculo local de rutas a pie sobre el grafo peatonal OSM con indicaciones paso a paso.

## Historias tratadas

- **HU-099** (`HU-099.1`–`HU-099.7`): cliente público web adaptable (`1280 × 800` y `390 × 844`).
- **HU-015** (`HU-015.1`–`HU-015.5`): servicios cercanos desde una referencia.
- **HU-020**, **HU-021** y **HU-023**: origen/destino, ruta peatonal Dijkstra e indicaciones vinculadas al mapa.

## Verificación y límites

- Exportación estática web (`apps/mobile/dist/`), smoke test automatizado en Chromium (`scripts/test-web.mjs`), pruebas de dominio y validación Android API 36.
- **Excepción aceptada:** sin build nativo iOS ni matriz completa de otros navegadores fuera de Chromium.
