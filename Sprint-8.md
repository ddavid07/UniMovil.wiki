# Sprint 8 · Gestión de incidencias y auditoría

- **Estado:** Cerrado y aceptado por el Product Owner el 30 de noviembre de 2026 (`PR #65`, `#66`, `#70`, `#71`, `#72`, `#73`, `#74`).
- **Documento detallado:** [`docs/iterations/sprint-08/README.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-08/README.md).

## Objetivo y alcance

Completar el ciclo de moderación y trazabilidad de incidencias: roles verificados en servidor (`user`, `manager`, `admin`), máquina de estados (`received` → `under_review` → `in_progress` → `resolved` / `closed`), publicación explícita separada del estado operativo, auditoría de solo lectura sin secretos, aplicación administrativa separada (`apps/admin` en React/Vite) y seguimiento/confirmaciones para la persona usuaria en móvil y web (`T6`).

## Historias tratadas

- **HU-054** y **HU-055**: cola filtrable, clasificación, asignación, transiciones válidas, historial y respuesta visible al informante.
- **HU-056**: confirmaciones privadas de vigencia (`still_active` / `resolved`) con caducidad de 30 días y consulta agregada en gestión.
- **HU-077** y **HU-097**: consulta administrativa de auditoría y primer corte de trazabilidad de cambios relevantes.

## Avance y estado de verificación

- **API, BD y `apps/admin` (`PR #66`):** `RolesGuard`, migración `0004`, `IncidentManagementService`, `IncidentAuditService`, panel `apps/admin`, pruebas API y pruebas admin integradas en `main`.
- **Cliente móvil y web (`T6`, `#70`–`#74` y cierre `#76`/`#77`):** detalle propio con historial/respuesta al informante sin notas internas y confirmaciones públicas/propias (`PR #73` `e05c327`: `api:test` `26/26`, `admin:test` `5/5`, `test:ci` `69/69`; consolidación de aceptación en `#76`/`#77`: `api:test` `34/34`, `admin:test` `9/9`, `test:ci` `69/69`, `test:web`, `export:android` y `test:local-supabase` en verde).
- **Límites vigentes y retrospectiva:** validación nativa iOS como excepción documentada por falta de macOS/Xcode (`export:ios` comprueba el bundle JS) y datos/cuentas sintéticas locales hasta contar con entorno gestionado y política institucional. **Retrospectiva:** sin registro contemporáneo (`M-02` RTF 30/11/2026); acción correctiva de cierre pendiente de evaluación en la siguiente retrospectiva celebrada.
