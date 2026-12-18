# Plan de Reducción, Supervisión y Gestión del Riesgo (RSGR)

El registro completo, las escalas de probabilidad/consecuencia, la matriz SQAS-SEI y las fichas detalladas de cada riesgo se mantienen en [`docs/risks/risk-management-plan.md`](https://github.com/ddavid07/UniMovil/blob/main/docs/risks/risk-management-plan.md).

## Resumen priorizado vigente (`RG-01`–`RG-13`)

| ID        | Riesgo                                                                                      | Tipo                     | Nivel  | Exp. | Tratamiento principal                                                                                 |
| --------- | ------------------------------------------------------------------------------------------- | ------------------------ | :----: | :--: | ----------------------------------------------------------------------------------------------------- |
| **RG-02** | Incertidumbre de accesibilidad en rutas y recursos (`HU-024`)                               | Técnico / datos          | **IN** |  16  | Conservar desconocido lo no verificado; no etiquetar como accesible sin confirmación.                 |
| **RG-06** | Operación con datos reales sin titularidad, SMTP o moderación                               | Operación / privacidad   | **IN** |  16  | Limitar Sprints actuales a Supabase local y cuentas/incidencias sintéticas.                           |
| **RG-10** | Dependencia de código o textos con IA sin revisión ni dominio                               | Proceso / equipo         | **IN** |  16  | PRs acotadas, revisión del diff, pruebas entendidas y validación en RTF.                              |
| **RG-05** | Falta de validación nativa interactiva Android/iOS y de inspección del mapa                  | Técnico / verificación   | **H**  |  15  | CI acredita builds y arranque de simulador, pero TalkBack/VoiceOver (`HU-095.4`), la legibilidad nativa del mapa (`HU-100.2`) y la instalación física app-sobre-app (`HU-098.4`) siguen sin verificarse en dispositivos. Sprint 14 se aceptó con excepción; véase el backlog. |
| **RG-01** | Cobertura, grafo peatonal o catálogo OSM incompletos o desactualizados                      | Técnico / datos          | **H**  |  12  | Preservar procedencia, licencia y fecha; no inferir apertura ni accesos.                              |
| **RG-07** | Vulnerabilidades y avisos en dependencias del monorepo                                      | Técnico / mantenimiento  | **H**  |  12  | GitHub mostraba 7 alertas abiertas el 18/12/2026 (2 críticas, 4 moderadas y 1 baja). PR #138/#139 proponen Vite `7.3.8`; #141 agrupa otras actualizaciones. Siguen abiertas, no se cuentan como resueltas. |
| **RG-11** | Acumulación de trabajo y pérdida de ritmo en futuras iteraciones                            | Proyecto / planificación | **H**  |  12  | Sprints 1–7 integrados en `PR #50` sin acta formal de aceptación PO y Sprints 8–14 aceptados por el PO (Sprint 14 con `T8` parcial); la verificación nativa pendiente se trasladó al backlog y a `RG-05`. |
| **RG-03** | Disponibilidad y condiciones del proveedor de teselas OSM                                   | Técnico / proveedor      | **M**  |  9   | Bajo volumen interactivo, atribución visible y sin precarga ni uso offline.                           |
| **RG-04** | Vigencia de horarios estáticos de EMT (sin tiempo real)                                     | Técnico / datos          | **M**  |  9   | Mostrar fecha del snapshot GTFS y enlace oficial de avisos EMT.                                       |
| **RG-12** | Desfase entre código, contratos, documentación y Wiki                                       | Proceso / configuración  | **M**  |  9   | Mantener `docs/` como fuente única y actualizar trazabilidad en cada PR.                              |
| **RG-13** | Rotura regresiva de contratos, tipado o CI al ampliar el monorepo y sus clientes            | Técnico / integración    | **M**  |  9   | CI cubre los cuatro workspaces, `build:verify`, `test:scripts`, `test:admin-web`, matriz Firefox/WebKit (`ADR-0024`) y `native-builds.yml` (`#140`, `rev. 18/12/2026`). |
| **RG-09** | Exposición de secretos o datos personales en repo o registros                               | Seguridad / privacidad   | **M**  |  8   | Secret scanning, push protection, `.env.local` ignorado y redacción en auditoría.                     |
| **RG-08** | Diferencia entre workflows locales y Settings efectivos de GitHub                           | Proyecto / config.       | **L**  |  6   | Contrastar periodicidad de protección de `main` y checks requeridos con ADR-0006.                     |

## Criterio de seguimiento

- **IN** (Intolerable) y **H** (Alto): acciones obligatorias de reducción, supervisión y respuesta en cada Sprint.
- **M** (Medio) y **L** (Bajo): seguimiento continuo ante cambios de fuentes, dependencias o configuración.
- Cada Sprint añade además sus riesgos específicos en [`docs/iterations/`](https://github.com/ddavid07/UniMovil/tree/main/docs/iterations).
