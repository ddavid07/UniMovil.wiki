# Flujo de desarrollo

## Trabajo de producto

1. Consulta el [Product Backlog](https://github.com/ddavid07/UniMovil/blob/main/docs/backlog/product-backlog.md) y las historias completas en [docs/requirements/user-stories](https://github.com/ddavid07/UniMovil/tree/main/docs/requirements/user-stories).
2. Refina las historias próximas: aclara el valor, los criterios de aceptación, las reglas y las dependencias.
3. En la Sprint Planning, acuerda un Sprint Goal, selecciona trabajo que contribuya al objetivo y prepara un plan inicial.
4. Durante el Sprint, integra y verifica el incremento y adapta el trabajo para alcanzar el objetivo.
5. En la Sprint Review, inspecciona el incremento con las personas interesadas, registra el feedback y adapta el backlog.
6. En la Sprint Retrospective, acuerda mejoras concretas para el siguiente ciclo.

La guía completa está en [docs/methodology](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/README.md), incluida la [Definition of Done](https://github.com/ddavid07/UniMovil/blob/main/docs/methodology/definition-of-done.md). Los planes y resultados se guardan en `docs/iterations/`; las actas se registran en `docs/meetings/` cuando las reuniones se celebran.

## Cambios técnicos y documentación

Mantén la documentación versionada en `docs/` junto al código. Registra decisiones arquitectónicas relevantes en [docs/adr](https://github.com/ddavid07/UniMovil/tree/main/docs/adr) (incluido el ADR-0024 aceptado, que define reproducibilidad, matriz web y builds nativos en CI; consulta el [Sprint 13](Sprint-13)). Sigue la [guía para contribuir](https://github.com/ddavid07/UniMovil/blob/main/CONTRIBUTING.md) para las convenciones de ramas, commits, pull requests y comprobaciones (`format:check`, `lint`, `typecheck`, `test:scripts`, `test:ci`, `api:test`, `admin:test`, `admin:build`, `build:verify`, `test:local-supabase`, `test:web`, `test:admin-web` y `test:web:matrix`).
