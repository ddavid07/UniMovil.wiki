# Sprint 1 · Mapa del campus y búsqueda local

- **Estado:** Cerrado (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-01/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-01/README.md).

## Objetivo y alcance

Entregar la base navegable de UniMovil sobre el Campus de Moncloa sin requerir cuenta ni permisos de ubicación: delimitación del campus (OSM `way 30648317`), catálogo inicial de 20 lugares con procedencia verificable, mapa interactivo con atribución OSM visible y buscador tolerante a tildes con alternativa textual.

## Historias tratadas

- **HU-010** (`HU-010.1`–`HU-010.5`): consultar el mapa del campus.
- **HU-013** (`HU-013.1`–`HU-013.5`): buscar lugares por nombre, categoría o alias.
- **HU-001** (primer corte público): acceso abierto sin registro.

## Verificación y límites

- Validado en development build nativo Android (emulador `UniMovil_API_36`), formato, ESLint, TypeScript, 9 suites / 21 pruebas iniciales y exportaciones Android/iOS JS.
- **Excepción aceptada:** sin build ni validación nativa iOS por ausencia de macOS/Xcode.
