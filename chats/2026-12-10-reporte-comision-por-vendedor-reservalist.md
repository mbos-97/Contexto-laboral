# Reporte "Comision por Vendedor" (COMISIONVENDEDOR) en Ventas › Reservas

- **Fecha:** 2026-12-10
- **Proyecto / cliente:** iTRAFFIC (reporte creado para Caracol)
- **Actualiza a:** No aplica

## Objetivo
Explicar cómo funciona el reporte de comisiones de vendedores del listado de reservas.

## Estado final
Terminado: explicación dada a partir del código.

## Decisiones y por qué
- Reporte `COMISIONVENDEDOR`, título "Comision por Vendedor", módulo `RESERVALIST`, SP `iLRESERVA_ListItraffic`, plantilla `COMISIONVENDEDOR.cshtml`. El alta automática en `informesweb` sólo corre en la base `iTraffic_Caracol`. [código]
- Usa los filtros del listado de reservas y luego **sólo deja reservas con prefijo MB u OP**. [código]
- La comisión **no** se calcula con el % del vendedor: se toma de las órdenes de pago. Por reserva busca `mov_ord` con `nro_cuenta` = config `NROCUENTACOMISION`; "Orden de Pago" = `ordenpag.nro_doc` y "Comision" = `mov_ord.Dolares`. Sin OP a esa cuenta, la comisión queda en 0 y la OP vacía. [código]
- "Monto Bruto" = `preciobrutol` de la reserva. [código]
- Agrupa por vendedor de la reserva (`reserva.cod_vdor`): columnas Reserva, Orden de Pago, Pasajero (titular), Monto Bruto, Comision; total de comisión por vendedor y resumen general (bruto y comisión). [código]
- Si la reserva tiene varias líneas de OP a esa cuenta, el UPDATE toma una sola (no suma). [código]

## Archivos, tablas y objetos relevantes
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iLRESERVA_ListItraffic.sql (bloques `@namereport = N'COMISIONVENDEDOR'`, ~líneas 3083 y 3432)
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp_Configs/InformesWebDefaultInsert.sql (~643)
- Softur.Serene.Web/Modules/Reports/Templates/COMISIONVENDEDOR.cshtml; Texts.cs (Reports.COMISIONVENDEDOR)
- Tablas: reserva, mov_ord, ordenpag, config (`NROCUENTACOMISION`), informesweb
- También existe en iLRESERVA_List_Grupos_Itraffic e iLCONTRATO_ListItraffic.

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
- `git pull` falló (TFS sin conexión) — se usó la copia local (último commit 2026-12-07).

## Riesgos
- Si la OP de comisión no se imputa a la cuenta `NROCUENTACOMISION`, el reporte muestra 0.
- Reservas con otro prefijo (no MB/OP) no aparecen.

## Pendientes
No aplica.

## Cómo validar
Emitir el reporte desde Ventas › Reservas y cotejar una reserva con su OP a la cuenta de comisiones.

## Datos que pueden quedar viejos
- Código leído — commit local del 2026-12-07 — (foto al 2026-12-10)
