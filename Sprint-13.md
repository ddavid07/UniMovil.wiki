# Sprint 13 · Resiliencia, accesibilidad y preparación de versión

- **Estado:** Cerrado por aceptación del Product Owner el 16/12/2026 e integrado mediante [PR #134](https://github.com/ddavid07/UniMovil/pull/134), tras pasar sus checks requeridos de CI.
- **Documento detallado:** [Plan, inspección y cierre del Sprint 13](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-13/README.md).
- **Evidencia web y de builds:** [registro de verificación](https://github.com/ddavid07/UniMovil/blob/main/docs/iterations/sprint-13/build-evidence.md).

## Resultado y límites aceptados

- `HU-094` aceptada completa: errores y estados de desconexión diferenciados, con reintentos seguros.
- `HU-095`: CI cubre builds Android/iOS, matriz web, teclado y zoom real al 200 %. Siguen pendientes los recorridos con TalkBack y VoiceOver en dispositivos; no se declara cerrada la historia.
- `HU-096.1/.2/.5` aceptados. `HU-096.3/.4` continúan abiertos hasta que se apruebe y configure un canal institucional de soporte.
- `HU-098.1–.3` aceptados y migración poblada comprobada. La actualización física app-sobre-app de `HU-098.4` queda pendiente antes de distribuir.
- La PR #134 añade una regresión para activar directamente el marcador de Isaac Peral en ventanas estrechas y actualiza `cross-spawn` a `7.1.2` frente a tres alertas críticas/altas. El riesgo de dependencias restante se mantiene en `RG-07`.

La aceptación del Sprint no satisface criterios sin evidencia, no autoriza distribución y no se presenta como Sprint Review o retrospectiva. No consta un acta de reunión para este cierre.
