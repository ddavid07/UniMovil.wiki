# Sprint 4 · Transporte público EMT y rutas multimodales

- **Estado:** Cerrado (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-04/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-04/README.md).

## Objetivo y alcance

Integrar el snapshot GTFS oficial de EMT (25 líneas y 65 paradas del campus), consulta de recorridos, paradas ordenadas, horarios programados según tipo de día y comparación directa entre desplazamiento a pie y autobús con acceso peatonal ([ADR-0013](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0013-emt-gtfs-and-transit-routing.md)).

## Historias tratadas

- **HU-026** y **HU-027**: consulta de líneas de autobús, paradas, horarios programados y enlace oficial de avisos EMT.
- **HU-022** y **HU-025**: comparación de alternativas a pie y en autobús con ajuste de preferencias disponibles.

## Verificación y límites

- Pruebas unitarias/componentes GTFS (`domain/transit.test.ts`, `TransitPanel.test.tsx`, `RoutePlanner.test.tsx`), smoke web en Chromium sobre línea `44` y validación Android API 36.
- **Límites vigentes:** no ofrece llegadas en tiempo real (`HU-028`) ni rutas calculadas en bicicleta; validación nativa iOS pendiente de macOS/Xcode.
