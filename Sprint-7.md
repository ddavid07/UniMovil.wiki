# Sprint 7 · Comunicación y consulta de incidencias

- **Estado:** Cerrado en entorno local (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-07/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-07/README.md).

## Objetivo y alcance

Habilitar el envío autenticado de incidencias privadas (`received`/`private`) con ubicación manual dentro de la cobertura del campus, adjuntos validados (JPEG/PNG/WebP, hasta 3 imágenes de 5 MiB, eliminación EXIF y normalización WebP en bucket privado según [ADR-0016](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0016-private-incident-evidence-storage.md)), historial propio y consulta pública minimizada según [ADR-0018](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0018-incident-visibility-and-moderation.md).

## Historias tratadas

- **HU-050**–**HU-053**: comunicar incidencia, adjuntar evidencias privadas, consultar historial propio y consultar feed público con filtro por categoría, estado y radio aproximado (`250/500/1000 m`).

## Verificación y límites

- Pruebas API (`incidents.service.spec.ts`), pruebas de zona (`incident-zone.test.ts`), integración Supabase local (`test-local-supabase.mjs`), recorrido web Chromium y Android API 36 con fixture sintética.
- **Límites vigentes:** no se configuran moderación institucional ni incidencias reales; las operaciones de gestión pertenecen al [Sprint 8](Sprint-8).
