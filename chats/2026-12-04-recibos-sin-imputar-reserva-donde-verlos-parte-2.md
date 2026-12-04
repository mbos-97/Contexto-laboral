# Recibos sin imputar a reserva: salen con saldo negativo (parte 2)

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** General (iTRAFFIC / Serenity)
- **Actualiza a:** [2026-12-04-recibos-sin-imputar-reserva-donde-verlos.md](2026-12-04-recibos-sin-imputar-reserva-donde-verlos.md)

## Objetivo
Confirmar si un recibo sin imputar sale en negativo en Saldo cliente.

## Estado final
Confirmado desde el código: sí. No se probó en un sistema.

## Decisiones y por qué
- Saldo = débito - crédito; el recibo (`resta_ccc` = 1) es crédito, así que sin reserva queda negativo, a favor del cliente. [código]
- Con Origen "Comprobantes", la columna Imputación muestra "SIN-IMPU-" + número de comprobante en lo que no tiene factura. Un recibo con reserva pero sin factura también lo lleva: sin reserva = además Reserva vacía. [código]
- "CON SALDO NEGATIVOS" trae también otros saldos a favor (por ejemplo, N/C sin compensar o cobros de más). [código]
- Una devolución (DEV) sin reserva suma, sale en positivo. Los sin reserva ni factura se agrupan todos juntos para el filtro TipoSaldo: se muestran o se ocultan en bloque según el neto. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: SP `iLSALDRVA_ListItraffic.sql` (armado de `#ilsaldrva_tmprva`, `#tmpsaldos` y `SIN-IMPU-`); tablas `Recibo`, `Rec_rva`, `Comprob`.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con `IMPUCCXRVA = .T.` la imputación se arma por reserva y la etiqueta puede variar. [código]

## Pendientes
No aplica.

## Cómo validar
Emitir un recibo de prueba sin reserva y verlo en Saldo cliente con saldo negativo y Reserva vacía.

## Datos que pueden quedar viejos
No aplica.