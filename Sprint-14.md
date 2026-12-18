# Sprint 14 · Pulido visual, tokens de diseño y accesibilidad AA

- **Estado:** Aceptado por el Product Owner el 18/12/2026 con excepción limitada. T1–T7 completadas; T8 sigue parcial porque no se han ejecutado TalkBack/VoiceOver ni la inspección nativa de mapa en dispositivos físicos. Los cinco integrantes validaron la retrospectiva final por videollamada.
- **Documento detallado:** [`docs/iterations/sprint-14/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/README.md)
- **Guía de diseño y tokens:** [`docs/development/ui-design-tokens.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/development/ui-design-tokens.md)

## Sprint Goal

Unificar el sistema visual de UniMovil hacia una interfaz cartográfica más limpia, legible y coherente con la identidad de la UCM, corrigiendo los contrastes y riesgos de reflow pendientes de WCAG 2.2 AA (`HU-095`) sin alterar el mapa base OSM (`ADR-0007`), los contratos ni la lógica de negocio.

## Historias del Sprint Backlog

- **`HU-095` (WCAG 2.2 AA):** corregir contrastes pendientes (marcadores web, inicial seleccionada en resultados, bordes de control `>= 3:1`), diferenciación no solo cromática en mapa y bandeja de notificaciones («Sin leer»), suelo tipográfico `>= 12 px`, reflow a `320 px` y ampliación al `200 %`.
- **`HU-010` y `HU-099` (refinamiento visual):** perímetro del campus más ligero, paridad visual de rutas y marcadores Web/Nativo, ficha de lugar seleccionada con acceso rápido «Cómo llegar», cabecera adaptable a `320 px`, buscador/resultados limpios y atribución OSM siempre visible.
- **`HU-100` (aprobada y refinada por el PO; prioridad media, orden 54):** coherencia visual del sistema de diseño en cliente móvil, cliente web y panel administrativo (`apps/admin`); sus cinco criterios cubren tokens, mapa, estados, pantallas secundarias y administración.

## Decisión del Product Owner · 16/12/2026

HU-100 queda aprobada para Sprint 14 con prioridad media y orden 54 del Product Backlog. Se mantienen los cinco criterios registrados en la ficha: tokens compartidos; representación del mapa y sus atribuciones; estados semánticos; adaptación de pantallas al ancho y zoom; y operabilidad del panel administrativo. La revisión de accesibilidad de HU-095 es independiente. Esta decisión completa el refinamiento de T1; no constituye aceptación del incremento ni un evento Scrum celebrado.

## Guía de tokens AA y primitivos

- **Paleta:** granate UCM (`#B71234` / `#8F102C`) para identidad institucional; azul `#1557B0` para acciones cartográficas y foco; bordes de control `#667085` (`4,97:1`); tonos semánticos AA para éxito (`#166534` / `#E8F5EE`), peligro (`#9B1C31` / `#FCE8EC`) y advertencia (`#92400E` / `#FEF3C7`).
- **Tipografía y escala:** tipografía del sistema con suelo mínimo `12 px`, evitando alturas fijas que recorten al `200 %`; 3 niveles de elevación (`flat`, `raised`, `floating`).
- **Primitivos ligeros (`apps/mobile/src/shared/ui/`):** `SurfaceCard`, `ActionButton`, `FilterChip`, `CollapsibleSection` y `ScreenShell`, más la renovación visual de `StateBanner` y variables CSS equivalentes en `apps/admin`.

## Cortes de implementación (4 PRs)

1. **PR 14.1 (`feat/sprint-14-design-tokens`) — Integrado en [#126](https://github.com/ddavid07/UniMovil/pull/126) y [#127](https://github.com/ddavid07/UniMovil/pull/127):** tokens AA en `apps/mobile/src/shared/theme.ts`, 5 primitivos + barrel + pruebas en `apps/mobile/src/shared/ui/` (`SurfaceCard.tsx`, `ActionButton.tsx`, `FilterChip.tsx`, `CollapsibleSection.tsx`, `ScreenShell.tsx`, `index.ts`, `ui-primitives.test.tsx`), `:focus-visible` y fondo `#f6f8fb` en `apps/mobile/src/styles/web.css`, y renovación visual de `StateBanner` (`apps/mobile/src/shared/errors/index.tsx` y `states.test.tsx`).
2. **PR 14.2 (`codex/sprint-14-campus-map-refresh`) — Integrado en [#129](https://github.com/ddavid07/UniMovil/pull/129):** Capas y marcadores en `CampusMap.tsx` y `LeafletCampusMap.web.tsx`, cabecera y *Place Preview Card* en `CampusScreen.tsx`, `PlaceSearch.tsx`, `PlaceCategoryFilters.tsx`, `PlaceResults.tsx` y `MapAttribution.tsx`.
3. **PR 14.3 (`codex/sprint-14-mobile-consistency`) — Integrado en [#130](https://github.com/ddavid07/UniMovil/pull/130):** Paneles de herramientas (`RoutePlanner`, `TransitPanel`, `NearbyPlaces`, `MobilityResourcesPanel`) y pantallas secundarias (Avisos, Cuenta/Preferencias, Incidencias).
4. **PR 14.4 (`codex/sprint-14-admin-refresh`) — Integrado en [PR #131](https://github.com/ddavid07/UniMovil/pull/131):** Variables CSS AA y navegación adaptable en `apps/admin/src/styles.css` y `App.tsx`.

## Evidencia del corte PR 14.1

- **Ejecutado en local sobre `feat/sprint-14-design-tokens` (`6b60a5a`):**
  - `npm run format:check` (`All matched files use Prettier code style!`).
  - `npm run lint` (sin errores).
  - `npm run typecheck` (correcto en los 4 workspaces: `@unimovil/admin`, `@unimovil/api`, `@unimovil/mobile`, `@unimovil/contracts`).
  - `npm run test:ci`: `38` suites / `196` pruebas pasando (incluyendo contraste AA, tipografía, primitivos UI y banners semánticos).
  - `npm run export:web` (exportación web completada sin errores; `8` rutas estáticas).

## Verificación de 14.2 a 14.4 · 15 y 16/12/2026

Pasaron 208 pruebas de Jest, 26 de administración y 13 de scripts. El cliente público pasó en Chromium, Firefox y WebKit a 1280, 390 y 320 px. Se verificó el teclado en el cambio mapa/lista y en la navegación administrativa de Chromium con sesiones simuladas.

Tras la integración, la [PR #133](https://github.com/ddavid07/UniMovil/pull/133) corrige la activación de «Volver al campus», los filtros por teclado, la selección accesible en Avisos y el solapamiento del aviso de error del mapa. Se corrigió también el desplazamiento del mapa al pulsar un marcador. En la rama de seguimiento pasaron los 18 intentos de abrir el aviso a 320 px y las nueve combinaciones de navegador y ventana. Se revisó el foco a zoom real del 200 % en Chromium con datos simulados. Consulta las [pruebas, capturas y pasos de reproducción](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/verification.md).

## Aceptación del Product Owner · 18/12/2026

La [PR #136](https://github.com/ddavid07/UniMovil/pull/136) mejoró los mensajes de la interfaz. La [PR #140](https://github.com/ddavid07/UniMovil/pull/140) completó las pantallas secundarias y la auditoría de tipografía y contraste. En `dce6df8` pasaron la [CI web](https://github.com/ddavid07/UniMovil/actions/runs/50277630865), las [compilaciones nativas](https://github.com/ddavid07/UniMovil/actions/runs/50277630787) y [CodeQL](https://github.com/ddavid07/UniMovil/actions/runs/50277630864).

La [PR #142](https://github.com/ddavid07/UniMovil/pull/142) integró la preparación documental del cierre. Tras inspeccionar el código de `dce6df8`, el Product Owner acepta el incremento con una excepción limitada, según la [decisión y evidencia vigentes](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/README.md#aceptación-del-product-owner-18122026).

- **Criterios pendientes:** `HU-095.4` (uso con lector de pantalla en móvil) y la inspección nativa de legibilidad/paridad cartográfica de `HU-100.2` permanecen abiertas. TalkBack en Android y VoiceOver en iOS continúan como «Sin ejecutar».
- **Causa y evidencia:** no había dispositivos físicos Android ni iOS disponibles. CI compiló Android y completó la instalación y el arranque en simulador iOS, pero eso no demuestra la experiencia interactiva de accesibilidad ni sustituye la revisión visual en los teléfonos.
- **Riesgo aceptado para cerrar el Sprint:** puede haber problemas de foco/anuncios con lectores de pantalla o diferencias de legibilidad del mapa nativo. La decisión cierra el Sprint; no declara esos criterios cumplidos, conformidad WCAG completa ni autoriza distribución.
- **Seguimiento:** completar y registrar el [recorrido en dispositivos](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-14/verification.md#recorrido-nativo-pendiente) antes de cerrar `HU-095.4` y `HU-100.2`.
- **Revisión y retrospectiva.** La aceptación del PO corresponde a la inspección del incremento. No consta una Sprint Review formal con las partes interesadas. Según confirmó Pedro Cespón, los cinco integrantes validaron la [retrospectiva final](https://github.com/ddavid07/UniMovil/blob/entrega-final-2026-final/docs/delivery/sprint-reviews-and-retrospectives.md) y el plan de mejora en videollamada.

## Restricciones y exclusiones

- Respeto estricto a `ADR-0007` (teselas raster de OpenStreetMap sin descarga ni caché offline) y `ADR-0011`.
- Cumplimiento de WCAG 2.2 AA (`HU-095`), conservando `testID`, roles y etiquetas accesibles.
- Sin librerías UI externas pesadas, sin fuentes externas, sin gestos complejos de bottom sheet, sin modo oscuro y sin cambios en backend, API o contratos.
