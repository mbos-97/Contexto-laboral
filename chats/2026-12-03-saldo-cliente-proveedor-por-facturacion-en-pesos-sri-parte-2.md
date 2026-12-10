# Origen "Comprobantes" o "Comprobantes c/ Reservas" en saldo cliente y proveedor (SRI)

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** SRI Tour
- **Actualiza a:** [2026-12-03-saldo-cliente-proveedor-por-facturacion-en-pesos-sri.md](2026-12-03-saldo-cliente-proveedor-por-facturacion-en-pesos-sri.md)

## Objetivo
Responder si conviene usar "Comprobantes c/ Reservas" (`tipocc` 3) en lugar de "Comprobantes" (`tipocc` 2).

## Estado final
En cliente no; en proveedor sí, si se quiere ver la deuda abierta por reserva. Leído en el código, no probado en SRI. `[código]`

## Decisiones y por qué
- Cliente: `tipocc` 3 sigue el mismo camino que "Previstos" (1): toma `Factura` con `total <> 0` sin exigir `Nro_fact <> 0`, o sea que incluye lo no facturado. `tipocc` 2 sí exige número de factura. `[código]`
- Cliente: con `tipocc` 2 la reserva ya viene en cada línea; se agrupa con "Agrupar por reserva". `[código]`
- Proveedor: `tipocc` 3 toma las mismas facturas y OP, abiertas por reserva (`fac_ing.idreserva`, importe + IVA de cada línea). `tipocc` 2 toma el total de la factura (`fac_prov.Importe`), sin reserva. `[código]`
- Proveedor, `tipocc` 3: el filtro de moneda del comprobante no se aplica en el paso donde sí se aplica para 2, 5, 14 y 15. `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity: SP `iLSALDRVA_ListItraffic.sql` (líneas ~2032-2140, 2883-3003, 4974) e `iLSALDPRO_ListItraffic.sql` (~2690-2750, 3305-3480, 4217). Tablas `Factura`, `fac_prov`, `fac_ing`, `mov_ord`.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Proveedor, `tipocc` 3: si la suma de las líneas no coincide con el total de la factura (ej. percepciones fuera de las líneas), el saldo puede diferir del de `tipocc` 2. `[hipótesis]`

## Pendientes
- [ ] Probar las dos opciones con un proveedor en SRI — usuaria.

## Cómo validar
Proveedor: mismo operador, período y moneda $ con las dos opciones; comparar el saldo total.

## Datos que pueden quedar viejos
- Números de línea de los SP — (foto al 2026-12-03)
