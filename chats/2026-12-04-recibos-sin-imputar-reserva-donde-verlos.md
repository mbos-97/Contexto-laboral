# Recibos sin imputar a reserva: dónde ver los saldos

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** General (iTRAFFIC / Serenity)
- **Actualiza a:** No aplica (complementa [2026-12-03-saldo-cliente-proveedor-por-facturacion-en-pesos-sri.md](2026-12-03-saldo-cliente-proveedor-por-facturacion-en-pesos-sri.md))

## Objetivo
Saber si hay un reporte de saldos sin imputar para encontrar los recibos hechos sin reserva.

## Estado final
Respondido desde el código. No se probó en un sistema.

## Decisiones y por qué
- No se encontró un reporte exclusivo de recibos sin imputar; se ven en dos pantallas. [código]
- **Saldo cliente** (todos los clientes): Origen "Comprobantes" trae los recibos sin reserva sin necesidad de config (left join a reserva). TipoSaldo "CON SALDO NEGATIVOS" deja los saldos a favor; las filas sin reserva son los recibos sin imputar. También salen recibos con reserva pero sin factura. [código]
- Con Origen "Previstos" los recibos sin reserva sólo salen si `SALDCLISINRVA = .T.`; ahí la imputación es el número de recibo. [código]
- **Clientes › Reimputación** (un cliente por vez, agencia obligatoria): Tipo "Reserva" (`IMPT` 4) lista los recibos con saldo sin reserva mayor a 0,50 y permite imputarlos. Tipo "Factura" (3, el que viene por defecto) mira lo que no tiene factura. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Modules/Z_Reportes/SaldoCliente_List`, `Modules/F_Clientes/ReImputacion`, `Common/Navigation/NavigationItems.cs`; SP `iLSALDRVA_ListItraffic.sql` y `iLSALDRVA_ForReciboItraffic.sql`; función `fsp_SaldoRecibovsFactura.sql`; `ParameDefault.sql` (`TSPC`, `TSDO`, `IMPT`).
- Tablas: `Recibo`, `Rec_rva` (sin imputar = `idreserva` nulo o 0 y `tipo_pago` vacío), `Comprob`, `Config`.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Hay clientes con su propia versión del SP de saldo cliente: el resultado puede variar. [hipótesis]
- Reimputación figura en el menú de la edición CORP; puede no estar visible según edición o permisos. [código]
- Filtrar por vendedor o Grupo Tipo Rvas excluye los recibos sin reserva. [código]

## Pendientes
No aplica.

## Cómo validar
Con un recibo de prueba sin reserva, verlo en Saldo cliente (Comprobantes) y en Reimputación (Tipo Reserva) del mismo cliente.

## Datos que pueden quedar viejos
- Nombres de menú y filtros, traducibles por cliente — (foto al 2026-12-04)
