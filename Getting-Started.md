# Guía para empezar

## Preparar el entorno

1. Clona el [repositorio principal](https://github.com/ddavid07/UniMovil).
2. Lee el `README.md` de la raíz para conocer el estado y el propósito del proyecto.
3. Sigue la [guía para contribuir](https://github.com/ddavid07/UniMovil/blob/main/CONTRIBUTING.md) para preparar el entorno y conocer las comprobaciones.
4. Revisa el [índice de documentación](https://github.com/ddavid07/UniMovil/blob/main/docs/README.md), las [historias de usuario](https://github.com/ddavid07/UniMovil/tree/main/docs/requirements/user-stories) y el [Product Backlog](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md).

Los requisitos y comandos de desarrollo deben seguir la guía del repositorio (Node.js `26.13.1`, npm `11.20.0` y Supabase local para cuentas, incidencias y gestión). No se deben asumir versiones, servicios o comandos de etapas anteriores del proyecto.

## Aplicaciones del monorepo

- `apps/mobile`: cliente público Android, iOS y exportación web.
- `apps/api`: API REST NestJS con OpenAPI, Auth/BFF, gestión de incidencias, avisos oficiales, catálogo, accesibilidad, salud de datos, cuentas y roles, transporte/importación GTFS, personalización/notificaciones y auditoría.
- `apps/admin`: panel administrativo React/Vite separado para cola de incidencias, avisos, catálogo, accesibilidad, estado de datos, cuentas y roles, transporte/GTFS y auditoría (`npm run admin:dev`).
- `packages/contracts`: esquemas Zod y reglas compartidas.

## Antes de contribuir

- Comprueba las convenciones del repositorio y el estado de la rama en la que trabajas.
- Relaciona los cambios de producto con una historia de usuario, incidencia o decisión relevante.
- No incluyas secretos ni datos personales en Git, incidencias, capturas o logs.
- Sigue la guía de contribución para el flujo de ramas, pull requests y comprobaciones.
