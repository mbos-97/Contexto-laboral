# Saldo de NC de proveedor en Saldos Proveedores: cómo filtrar para que no sea confuso

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Trips South America (TSA)
- **Actualiza a:** [2026-11-30-saldo-nota-credito-proveedor-usada-en-op-tsa-parte-2.md](2026-11-30-saldo-nota-credito-proveedor-usada-en-op-tsa-parte-2.md)

## Objetivo
La usuaria filtró como decía el correo y no llegaba a los mismos números: la información se veía confusa.

## Estado final
Terminado: se identificaron las causas y se rehízo el correo con el filtro por número de comprobante.

## Decisiones y por qué
- Causas de la confusión [datos]: con sólo operador + origen salen ~485 líneas de todo el proveedor, paginadas de a 20, y la NC queda casi al final (fila 476); sin Moneda el reporte sale en dólares (NC = −8.181,88); en Origen 5 la fecha de la NC es la de la primera OP (27/08/2026), no la de la NC (22/10/2026); las NC y su uso salen con signo negativo.
- Solución: agregar el filtro "Editar filtro" (abajo a la derecha de la grilla) Nro.Comp contiene <número de la NC>. Se aplica en el SP (`@whereExpr`). [datos]
  - Origen 3 + ese filtro: 4 líneas = la NC (−12.641.004,60) + una línea O/P por cada uso (Pagos −1.492.128 / −488.858,80 / −358.983,90). Restando los usos sale el saldo.
  - Origen 5 + ese filtro: 1 línea con Costo −12.641.004,60, Pagos −2.339.970,70, Saldo −10.301.033,90.
- En el Origen 3, las líneas de uso de la NC tienen Nro.Comp = número de la NC; las de pago imputado a la reserva tienen Nro.Comp = "OP" + número de OP. [datos]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/Z_Reportes/SaldoProveedor_List/SaldoProveedor_ListService.cs` (`request.Criteria` → `@whereExpr`), `SaldoProveedor_ListGrid.ts` (paginado, filtros). SP `iLSALDPRO_ListItraffic`.

## Cambios hechos
Ninguno en TSA (sólo consultas y filtros en pantalla).

## Errores y cómo se resolvieron
- Correo anterior sin filtro por Nro.Comp — resultado imposible de ubicar entre cientos de líneas — se agregó el filtro y se aclaró moneda, fechas y signos.

## Riesgos
Si la NC se usa en otra OP, cambian los importes del ejemplo.

## Pendientes
- [ ] Enviar el correo corregido a TSA — usuaria.

## Cómo validar
Saldos Proveedores › Operador JAZZ, Moneda P, TipoSaldo Todas, Fecha Comprob 01/01/2020–31/12/2027, Origen 5, Editar filtro Nro.Comp contiene 000900000523 → una línea con saldo −10.301.033,90.

## Datos que pueden quedar viejos
- JAZZ: 485 líneas en Origen 5 con fechas 2020–2027 — (foto al 2026-11-30)
- Saldo NC 000900000523 — $10.301.033,90 — (foto al 2026-11-30)
