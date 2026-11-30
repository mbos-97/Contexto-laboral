# Limpieza de reporte de reservas Cuenca del Plata: cantidad, venta total, saldo y pendiente de pago

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Cuenca del Plata (cod_agcia 449)
- **Actualiza a:** No aplica

## Objetivo
Limpiar el reporte dinámico "Informe Reservas" (Softur.Serene.Reports.DinamicReportFomDb) y dejar cantidad de reservas, venta total, saldo y una columna "Pendiente de pago" = Venta total − Saldo.

## Estado final
Terminado. Excel con hoja **Resumen** (por vendedor + TOTAL) y hoja **Detalle** (una fila por reserva, con filtro).

## Decisiones y por qué
- Agrupar el resumen por vendedor — el reporte original viene cortado por vendedor (encabezado "código, NOMBRE"). [decisión]
- "Pendiente de pago" = Total − Saldo, tal como lo pidió la usuaria. Ojo: en el reporte "Saldo" ya es lo adeudado, así que Total − Saldo representa lo cobrado; se le avisó. [decisión]
- Resumen con fórmulas COUNTIF/SUMIF sobre Detalle, para que se recalcule si se edita. [decisión]

## Archivos, tablas y objetos relevantes
- Origen: export del reporte dinámico, parámetros fec_rvadesde 20261101 – fec_rvahasta 20261127, tipoSaldo T, monedaSaldo P.
- Columnas usadas del origen: Reserva, Cliente, Pasajero, Apertura, Total, Saldo.
- Entregable: `Entregables/Reservas_CuencaDelPlata_Nov2026_limpio.xlsx`.
- Softur.Serenity: no se consultó (tarea de planilla).

## Cambios hechos
- Creado el Excel limpio.
- PROJECT_MEMORY.md: se movieron 9 filas del índice que habían quedado sueltas arriba del título a la sección 5.

## Errores y cómo se resolvieron
- Fechas de apertura mezcladas (texto d/m/aaaa y serial Excel) — se normalizaron a fecha.
- No hay Python en la PC — se usó Excel por COM desde PowerShell.

## Riesgos
- El "Resumen General" del origen suma 0,10 más en Total y Saldo que la suma de filas (redondeo del reporte).

## Pendientes
No aplica.

## Cómo validar
- Resumen TOTAL: cantidad 438 = suma de "Cant. Rva" del "Resumen Final X Tipo Reserva" del origen.

## Datos que pueden quedar viejos
- Reservas — 438; Venta total — 167.789.281,11; Saldo — 136.715.261,11; Total − Saldo — 31.074.020,00; vendedores — 61 (foto al 2026-11-27)
