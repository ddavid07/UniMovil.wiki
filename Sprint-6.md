# Sprint 6 · Cuentas, privacidad y favoritos

- **Estado:** Cerrado en entorno local (integrado en `main` mediante [PR #50](https://github.com/ddavid07/UniMovil/pull/50)).
- **Documento detallado:** [`docs/iterations/sprint-06/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-06/README.md).

## Objetivo y alcance

Construir la plataforma backend con NestJS, PostgreSQL/PostGIS, Drizzle y Supabase local ([ADR-0014](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0014-supabase-managed-platform.md) y [ADR-0015](https://github.com/ddavid07/UniMovil/blob/main/docs/adr/0015-supabase-auth-and-sessions.md)): registro con confirmación de correo, inicio/cierre de sesión (`SecureStore` en móvil y BFF con cookie/CSRF en web), recuperación de contraseña sin enumeración de cuentas, perfil mínimo, borrado de cuenta y favoritos privados.

## Historias tratadas

- **HU-001**–**HU-006**: acceso público, cuentas, sesión, recuperación, perfil y baja.
- **HU-014**, **HU-060**: ficha de lugar con favoritos privados persistentes entre sesiones.
- **HU-090**–**HU-093**: protección de cuenta, autorización en servidor, privacidad y consulta de datos propios (`HU-092` completada en Sprint 12 con preferencias persistentes).

## Verificación y límites

- Pruebas API (`AuthGuard`, contratos Zod), integración contra Supabase local (`scripts/test-local-supabase.mjs`), recorrido Chromium y validación en Android API 36 con cuentas sintéticas.
- **Límites vigentes:** no hay instancia remota alojada ni envío SMTP real; excepción nativa iOS vigente.
