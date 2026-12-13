# Sprint 14 · Pulido visual, tokens de diseño y accesibilidad AA (Plan propuesto)

- **Estado:** Plan futuro propuesto — pendiente de cierre del Sprint 13, refinamiento y aprobación del Product Owner. Sin implementación iniciada ni comprobaciones ejecutadas.
- **Documento detallado:** [`docs/iterations/sprint-14/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/README.md)
- **Guía de diseño y tokens:** [`docs/development/ui-design-tokens.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/development/ui-design-tokens.md)

## Sprint Goal propuesto

Unificar el sistema visual de UniMovil hacia una interfaz cartográfica más limpia, legible y coherente con la identidad de la UCM, corrigiendo los contrastes y riesgos de reflow pendientes de WCAG 2.2 AA (`HU-095`) sin alterar el mapa base OSM (`ADR-0007`), los contratos ni la lógica de negocio.

## Historias candidatas

- **`HU-095` (WCAG 2.2 AA):** corregir contrastes pendientes (marcadores web, inicial seleccionada en resultados, bordes de control `>= 3:1`), diferenciación no solo cromática en mapa y bandeja de notificaciones («Sin leer»), suelo tipográfico `>= 12 px`, reflow a `320 px` y ampliación al `200 %`.
- **`HU-010` y `HU-099` (refinamiento visual):** perímetro del campus más ligero, paridad visual de rutas y marcadores Web/Nativo, ficha de lugar seleccionada con acceso rápido «Cómo llegar», cabecera adaptable a `320 px`, buscador/resultados limpios y atribución OSM siempre visible.
- **`HU-100` (propuesta pendiente de validación del PO):** coherencia visual del sistema de diseño en cliente móvil, cliente web y panel administrativo (`apps/admin`).

## Guía de tokens AA y primitivos

- **Paleta:** granate UCM (`#B71234` / `#8F102C`) para identidad institucional; azul `#1557B0` para acciones cartográficas y foco; bordes de control `#667085` (`4,98:1`); tonos semánticos AA para éxito (`#166534` / `#E8F5EE`), peligro (`#9B1C31` / `#FCE8EC`) y advertencia (`#92400E` / `#FEF3C7`).
- **Tipografía y escala:** tipografía del sistema con suelo mínimo `12 px`, evitando alturas fijas que recorten al `200 %`; 3 niveles de elevación (`flat`, `raised`, `floating`).
- **Primitivos ligeros (`apps/mobile/src/shared/ui/`):** `SurfaceCard`, `ActionButton`, `FilterChip`, `CollapsibleSection` y `ScreenShell`, más la renovación visual de `StateBanner` y variables CSS equivalentes en `apps/admin`.

## Plan previsto (4 PRs pequeños)

1. **PR 14.1 (`feat/sprint-14-design-tokens`):** tokens AA en `theme.ts`, primitivos base, `:focus-visible` en `web.css` y renovación de `StateBanner`.
2. **PR 14.2 (`feat/sprint-14-campus-map-refresh`):** overlays y marcadores en `CampusMap.tsx` y `LeafletCampusMap.web.tsx`, cabecera y *Place Preview Card* en `CampusScreen.tsx`, `PlaceSearch.tsx`, `PlaceCategoryFilters.tsx`, `PlaceResults.tsx` y `MapAttribution.tsx`.
3. **PR 14.3 (`feat/sprint-14-mobile-consistency`):** paneles de herramientas (`RoutePlanner`, `TransitPanel`, `NearbyPlaces`, `MobilityResourcesPanel`) y pantallas secundarias (Avisos, Cuenta/Preferencias, Incidencias).
4. **PR 14.4 (`feat/sprint-14-admin-refresh`):** variables CSS AA y navegación adaptable en `apps/admin/src/styles.css` y `App.tsx`.

## Restricciones y exclusiones

- Respeto estricto a `ADR-0007` (teselas raster de OpenStreetMap sin descarga ni caché offline) y `ADR-0011`.
- Cumplimiento de WCAG 2.2 AA (`HU-095`), conservando `testID`, roles y etiquetas accesibles.
- Sin librerías UI externas pesadas, sin fuentes externas, sin gestos complejos de bottom sheet, sin modo oscuro y sin cambios en backend, API o contratos.
