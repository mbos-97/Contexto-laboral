# Cuenca: Fec_vto de la factura no es el vencimiento del file (parte 3)

**Fecha:** 2026-11-26
**Estado:** Respondido (código + datos ya relevados; el navegador se cerró antes de cruzar con `reserva.Fec_vence`).

## Hallazgos
- La usuaria cree que el vencimiento de la factura sale del vencimiento del file. En el código estándar no: al generar la factura desde la reserva, `fec_vto = GETDATE()` (fecha en que se armó la factura) y el vencimiento del file va a **`fec_vto2 = reserva.fec_vence`**. Igual en `iFactura_CreateParcialxDet`. [código]
- Coincide con los datos: IP6981 armada el 02/11 → Fec_vto 02/11; IOZ570 armada el 21/11 → Fec_vto 21/11. [datos]
- `FacturaElec_FromVenta` con `FCHVTOPAGORVA=.T.` manda `Fec_vto` (no `Fec_vto2`) a ARCA. Las pre-facturas generadas días antes y enviadas después viajan con vencimiento viejo → rechazo 10036. [código]
- Regenerar la factura el mismo día que se envía también lo resuelve (Fec_vto = hoy). [código; no probado]

## Softur.Serenity consultado
- `ScriptsBD/Sp/iReserva_FacturaCreateUpdatexIdxMoneda.sql` (l. ~1436 y 1476), `iFactura_CreateParcialxDet.sql` (l. ~1396 y 1436), `FacturaElec_FromVenta.sql`.
