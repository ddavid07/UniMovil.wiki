# Memoria del proyecto

La memoria completa y versionada junto al código se encuentra en [`docs/memory/project-memory.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/memory/project-memory.md). Resume de manera trazable el producto, el proceso seguido y las evidencias comprobadas sin atribuir reuniones o pruebas no realizadas.

## Estructura de la memoria (7 capítulos)

1. **Introducción y contexto:** movilidad en el Campus de Moncloa (UCM), objetivos y alcance funcional público frente a gestión.
2. **Proceso de desarrollo y organización:** Scrum con Product Owner (`@ddavid07`), Scrum Master (`@Naoufal33`) y equipo de Developers, criterios de aceptación y Definition of Done.
3. **Gestión de riesgos:** relación con el [Plan RSGR](Plan-RSGR), riesgos cartográficos/datos externos y riesgos de proceso e integración.
4. **Ingeniería de requisitos:** catálogo de 69 historias (`HU-001`–`HU-099`), criterios `HU-XXX.n`, análisis INVEST y Product Backlog.
5. **Arquitectura y diseño:** monorepo (`apps/mobile`, `apps/api`, `apps/admin`, `packages/contracts`, `supabase/`), Expo/MapLibre/Leaflet, NestJS + Drizzle, datos OSM/EMT y toolchain Node `26.13.1`.
6. **Registro de Sprints e incrementos:** síntesis verificable de Sprints 1–7, cierres de los Sprints 8 y 9, primer corte API/Admin del Sprint 10 y planes propuestos 11–13.
7. **Validación, conclusiones y límites vigentes:** separación estricta por suite/entorno, excepción iOS, `HU-024` abierta, ausencia de tiempo real EMT y uso local de Supabase con datos sintéticos.
