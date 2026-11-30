# Saldo de nota de crédito de proveedor usada como medio de pago en OP (TSA)

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Trips South America (TSA)
- **Actualiza a:** No aplica

## Objetivo
Ubicar en qué reporte se ve una nota de crédito de proveedor (NCC) usada como medio de pago en órdenes de pago y cómo baja su saldo con cada uso parcial. Ejemplo: NC id 2058 de JAZZ.

## Estado final
Terminado. El reporte es Saldo Proveedor (`Z_Reportes/SaldoProveedor_List`), con "Origen cuentas a pagar" en 5 (resumen) o 3 (detalle) y **con rango de Fecha Comprob cargado** (sin fechas devuelve 0 filas).

## Decisiones y por qué
- La NC de proveedor es `fac_prov` con `Tipo_comp = 'NCC'`. Al usarla en una OP se graba una línea `mov_ord` con `Tipo_pago = 'NCC'`, `Marca = 'H'` e `Idfac_prov` = id de la NC. [código]
- Saldo disponible = importe de la NC − suma de esas líneas `mov_ord` (`fsp_SaldoNCC`); es lo que ofrece la OP en créditos (`iLSALDPROV_ForOPA_Get_Creditos`, tipocc 1). [código]
- Saldo Proveedor (`iLSALDPRO_ListItraffic`), Origen [5] "Comprobantes resumido x imputación": una línea NCC con Costo = importe de la NC, Pagos = total usado y Saldo = remanente, y debajo cada O/P. [código] [datos]
- Origen [3] "Comprobantes c/ Reservas" (o [2] "Comprobantes"): línea NCC con el importe total y, por cada OP, una línea con NroComp = número de la NC (uso, saldo positivo) y otra con NroComp = OP + reserva (pago imputado). Filtrando por el número de la NC se ve cómo baja. [datos]
- En moneda D el uso de la NC se valoriza al cambio de la NC y el pago al de la OP, por eso las dos líneas de cada OP no son iguales en dólares; en moneda P coinciden. [datos]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Func/fsp_SaldoNCC.sql`; `ScriptsBD/Sp/iLSALDPROV_ForOPA_Get_Creditos.sql`; `ScriptsBD/Sp/iLSALDPRO_ListItraffic.sql`; `Softur.Serene.Web/Modules/Z_Reportes/SaldoProveedor_List/*` (Service, Columns: `tipocc` = parame `TSPC`, `tiposaldo` = parame `TSDO`); `Modules/Common/StoreProcedureKeys.cs`.
- Tablas: `fac_prov`, `mov_ord`, `ordenpag`, `comprobcambio`, `parame` (TSPC, TSDO).
- Valores TSPC: 1 Previstos, 2 Comprobantes, 3 Comprobantes c/ Reservas, 4 Previstos resumido x imputación, 5 Comprobantes resumido x imputación, 6 ídem c/Reservas, 7 Costo previsto, 10 Comprobantes resumido, 11 Previsto resumido.

## Cambios hechos
Ninguno (sólo consulta por los servicios de lectura de iTRAFFIC TSA).

## Errores y cómo se resolvieron
- Saldo Proveedor devolvía 0 filas — sin rango de Fecha Comprob no trae nada — se cargó un rango amplio.

## Riesgos
- En la grilla de Facturas Operadores la NC 2058 figura "SALDADA" con saldo −12.641.004,60 y pagado 0: esa pantalla no refleja el uso de la NC en OP; el dato correcto sale de Saldo Proveedor o del crédito ofrecido en la OP.
- Las OP tienen fecha anterior a la NC (agosto/septiembre vs 22/10/2026): el rango de fechas tiene que cubrir ambas.

## Pendientes
No aplica.

## Cómo validar
Saldo Proveedor › Operador JAZZ, Origen 5, TipoSaldo Todas, Moneda P, Fecha Comprob 01/01/2020–31/12/2027: línea NCC 000900000523 con −12.641.004,60 / −2.339.970,70 / −10.301.033,90.

## Datos que pueden quedar viejos
- NC id 2058 = NCC 000900000523, JAZZ (cod_oper 1444), $12.641.004,60, cambio 1545 — (foto al 2026-11-30)
- Usos: OP 0099004154 $1.492.128 (FI1118), OP 0099004155 $488.858,80 (FI1106), OP 0099004156 $358.983,90 (FI0924); saldo $10.301.033,90 — (foto al 2026-11-30)
