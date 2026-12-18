# Historias de Usuario

El catálogo completo se mantiene en [`docs/requirements/user-stories/`](https://github.com/ddavid07/UniMovil/tree/main/docs/requirements/user-stories). Las historias siguen la estructura **3C (Tarjeta, Conversación, Confirmación)**, utilizan identificadores únicos de criterio **`HU-XXX.n`** y cuentan con análisis **INVEST**.

## Inventario por área funcional (70 historias · 359 criterios)

| Área                                      | Rango             | Criterios | Ficha en `main`                                                                                                                                                        |
| ----------------------------------------- | ----------------- | :-------: | ---------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| **01 · Acceso y cuentas**                 | `HU-001`–`HU-007` |    34     | [01-account-access.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/01-account-access.md)                                             |
| **02 · Mapa, búsqueda y lugares**         | `HU-010`–`HU-017` |    44     | [02-campus-map-search-and-places.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/02-campus-map-search-and-places.md)                 |
| **03 · Rutas y transporte**               | `HU-020`–`HU-029` |    50     | [03-routes-and-transit.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/03-routes-and-transit.md)                                     |
| **04 · Accesibilidad y recursos**         | `HU-040`–`HU-045` |    29     | [04-accessibility-and-mobility-resources.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/04-accessibility-and-mobility-resources.md) |
| **05 · Incidencias y comunicaciones**     | `HU-050`–`HU-059` |    56     | [05-incidents-and-notices.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/05-incidents-and-notices.md)                               |
| **06 · Personalización y notificaciones** | `HU-060`–`HU-066` |    33     | [06-personalization-and-notifications.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/06-personalization-and-notifications.md)       |
| **07 · Administración y datos**           | `HU-070`–`HU-080` |    57     | [07-administration-and-data.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/07-administration-and-data.md)                           |
| **08 · Seguridad, privacidad y calidad**  | `HU-090`–`HU-098` |    44     | [08-security-privacy-and-quality.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/08-security-privacy-and-quality.md)                 |
| **09 · Cliente público web**              | `HU-099`          |     7     | [09-public-web-client.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/09-public-web-client.md)                                       |
| **10 · Coherencia visual y UX**            | `HU-100`          |     5     | [10-visual-consistency-and-ux.md](https://github.com/ddavid07/UniMovil/blob/main/docs/requirements/user-stories/10-visual-consistency-and-ux.md)                       |

## Roles de producto

- **Público:** consulta abierta de mapa, lugares, rutas, horarios GTFS, accesibilidad conocida e incidencias publicadas, sin registro ni ubicación obligatoria.
- **Usuario registrado:** además gestiona perfil, favoritos, envío privado de incidencias con evidencias, seguimiento propio y confirmaciones (`HU-056`).
- **Gestor:** revisa cola de incidencias, clasifica, asigna, transiciona estados y modera publicación desde `apps/admin`.
- **Administrador:** además consulta la auditoría administrativa de solo lectura (`HU-077`) y gestiona catálogo, accesibilidad, roles, fuentes y transporte/GTFS (Sprints 10–11).
