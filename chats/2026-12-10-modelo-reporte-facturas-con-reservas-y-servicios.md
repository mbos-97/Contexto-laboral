# Modelo del reporte de facturas con reservas y servicios (para validar con el cliente)

- **Fecha:** 2026-12-10
- **Proyecto / cliente:** Softur — iTRAFFIC. El pedido coincide con el ítem 03 de la propuesta Marpatag v3 ("Reporte de facturas con reservas y servicios"); la usuaria no nombró al cliente.
- **Actualiza a:** [2026-11-20-propuesta-requerimientos-marpatag-v3.md](2026-11-20-propuesta-requerimientos-marpatag-v3.md) (punto 03: allí se pedía al cliente el modelo; ahora lo propone Softur)

## Objetivo
Maqueta de un reporte que, para un período, liste por cliente las facturas emitidas; si la factura es múltiple, todas las reservas imputadas, y por cada reserva sus servicios. Debe salir de Reportes › Facturas de Ventas (FacturaVenta_List).

## Estado final
Terminado (maqueta con datos de ejemplo). Falta validarla con el cliente.

## Decisiones y por qué
- Base: Facturas de Ventas con lógica de "Agrupa x reserva" (`@tiposubdiario = 2` de `iLFACTCLI_ListItraffic`): una fila de `Factura` por reserva; la factura múltiple se reconoce por el mismo número (y `Factura.idenviomultiple`). [código]
- Servicios de cada reserva: tabla `Det_rva` (`Rva`, `Ts`, `Descrip`, `Cod_prov`, `In_`/`Out`, `Venta`/`Vental`, `Borrado`). [código]
- Jerarquía: Cliente › Factura (fecha, comprobante, Simple / Múltiple con cantidad, total) › Reserva (número, fecha salida, importe imputado) › Servicios (tipo, servicio, proveedor, fecha, pax, venta); subtotal por cliente y total del período. [decisión]
- Dos vistas: agrupada (imprimir / PDF) y plana (una línea por servicio, para filtrar o tabla dinámica). Hoja de puntos a validar: filtros, N/C, datos extra de reserva, costo/utilidad, IVA, facturación parcial (imputado ≠ suma de servicios), vistas. [decisión]

## Archivos, tablas y objetos relevantes
- `Trabajo/Entregables/Modelo reporte facturas con reservas y servicios (marca Softur).xlsx` y `.pdf` (PDF = vista agrupada, 1 página).
- Softur.Serenity (copia local; el `git pull` falló por TFS inaccesible): `Softur.Serene.Web/Modules/Z_Reportes/FacturaVenta_List/` (`FacturaVenta_ListColumns.cs`, `FacturaVenta_ListGrid.ts`: reportes con `ReportHelper.addPrintDinamicToolbutton(..., 'FACTURAVENTALIST')`), `ScriptsBD/Sp/iLFACTCLI_ListItraffic.sql`, `ScriptsBD/Tables/Det_rva.sql`, `Factura.sql`.

## Cambios hechos
- Excel armado por COM desde `pwsh` (script en scratchpad), PDF exportado por Excel y revisado como PNG.

## Errores y cómo se resolvieron
- COM de Excel desde PowerShell: "Unable to cast Double to String" al asignar `Value2` con un valor salido de una función o de `$( )` (queda envuelto en PSObject) o en una línea que antes asignó texto — solución: `[double]` directo en la asignación y líneas separadas para texto y número (o `.Formula`).
- `NumberFormat = '#,##0.00'` se vio como `2450000,000` (configuración regional) — usar `NumberFormatLocal = '#.##0,00'`.
- En PowerShell `$N` y `$n` son la misma variable (no distingue mayúsculas).

## Riesgos
- En facturación parcial el imputado a la reserva no coincide con la suma de servicios; el modelo muestra ambos. [hipótesis]

## Pendientes
- [ ] Validar el modelo con el cliente (puntos de la hoja "Puntos a validar") — usuaria.

## Cómo validar
Abrir el Excel: total general 6.955.000,00 en la vista agrupada = suma de "Venta servicio" de la vista plana.

## Datos que pueden quedar viejos
- Datos del modelo — ficticios (foto al 2026-12-10)
