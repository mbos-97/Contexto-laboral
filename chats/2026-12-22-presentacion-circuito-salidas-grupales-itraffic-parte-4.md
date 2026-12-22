# Presentación: circuito de salidas grupales en iTRAFFIC (parte 4, con hipervínculos)

- **Fecha:** 2026-12-22
- **Proyecto / cliente:** Softur, material comercial (base para demos)
- **Actualiza a:** [2026-12-22-presentacion-circuito-salidas-grupales-itraffic-parte-3.md](2026-12-22-presentacion-circuito-salidas-grupales-itraffic-parte-3.md)

## Objetivo
Aplicar la nueva revisión de la usuaria y hacer navegable la presentación.

## Estado final
v4 terminada: 8 páginas, marca Softur. Falta la revisión de la usuaria.

## Decisiones y por qué
- El diagrama del circuito (página 2) es el índice: cada cuadro enlaza a su página y cada página tiene "Volver al circuito". `[decisión]`
- Gestión interna y Reportes: sólo nombres de funcionalidades y reportes, sin imágenes referenciales. `[decisión]`
- Página de la salida: captura completa de la pantalla en lugar de recortes y tablas de ejemplo. `[decisión]`
- Los valores corregidos de la captura de autogestión quedan aprobados. `[decisión]`
- En la captura de la salida se cambiaron los rótulos "Contrato" por "Salida"; en la de la reserva se reemplazó el tipo de reserva, que mostraba un nombre comercial, por "SALIDAS GRUPALES". A validar por la usuaria. `[hipótesis]`

## Archivos, tablas y objetos relevantes
- Entregable: `Entregables/Presentacion - Circuito Salidas Grupales iTRAFFIC (marca Softur) v4.pdf`.
- `ContratoSelectProyeccionCobranzas` y los reportes de saldos respaldan "Proyección de cobranzas" y "Saldos por salida". `[código]`

## Cambios hechos
- PDF v4 nuevo; las versiones anteriores quedan sin cambios.

## Errores y cómo se resolvieron
- Hipervínculos en PDF: enlaces internos `<a href="#id">` en el HTML; Edge headless los conserva al imprimir.

## Riesgos
- En la demo en vivo la pantalla real dice "Contrato", distinto de la captura. `[datos]`

## Pendientes
- [ ] Validar la v4 (usuaria).

## Cómo validar
Abrir el PDF, hacer clic en cada cuadro de la página 2 y volver con el botón superior izquierdo.

## Datos que pueden quedar viejos
No aplica.
