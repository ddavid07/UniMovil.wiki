# Sprint 5 · Accesibilidad y recursos de movilidad

- **Estado:** Cerrado (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50); `HU-024` permanece abierta).
- **Documento detallado:** [`docs/iterations/sprint-05/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-05/README.md).

## Objetivo y alcance

Incorporar recursos de movilidad (aparcamientos, bicicletas/patinetes, carga y mantenimiento, accesos adaptados) conservando procedencia, licencia y estado de certeza conforme a [ADR-0017](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0017-accessibility-data-confidence.md), junto con preferencias de sesión y filtrado conservador de escaleras conocidas.

## Historias tratadas

- **HU-024** (corte seguro): evita escaleras conocidas pero no etiqueta una ruta como accesible sin atributos confirmados (historia abierta).
- **HU-040**–**HU-045**: preferencias en sesión y consulta honesta de recursos y cercanía sin inferir disponibilidad ni autorización sin fuente.

## Verificación y límites

- Pruebas de certeza y filtrado en `domain/mobility.test.ts`, validación Android API 36 y revisión de alternativas textuales.
- **Límites vigentes:** `HU-024` sigue abierta hasta disponer de datos confirmados de accesibilidad en campo; excepción nativa iOS vigente.
