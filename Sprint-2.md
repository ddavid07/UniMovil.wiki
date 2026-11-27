# Sprint 2 · Ubicación puntual y filtros del mapa

- **Estado:** Cerrado (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-02/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-02/README.md).

## Objetivo y alcance

Incorporar la consulta puntual de ubicación en primer plano (explicación previa, conservación exclusiva en memoria y timeout de 15 segundos) y el filtrado por las seis categorías del catálogo sincronizado entre mapa, leyenda no dependiente solo del color y lista textual.

## Historias tratadas

- **HU-011** (`HU-011.1`–`HU-011.7`): mostrar la ubicación actual bajo acción explícita.
- **HU-012** (`HU-012.1`–`HU-012.7`): filtrar categorías, restablecer estado vacío y reactivar categoría oculta al seleccionar desde búsqueda.

## Verificación y límites

- Validación en emulador Android API 36 (permiso, rechazo, desactivación y filtros) y pruebas unitarias/componentes en Jest.
- **Excepción aceptada:** validación nativa iOS pendiente de entorno macOS/Xcode.
