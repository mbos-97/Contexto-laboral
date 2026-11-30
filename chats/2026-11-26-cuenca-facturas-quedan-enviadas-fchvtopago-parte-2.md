# Cuenca: por qué se informa la fecha de vencimiento a ARCA (parte 2)

**Fecha:** 2026-11-26
**Estado:** Respondido.

## Hallazgos
- ARCA exige `FchVtoPago` (junto con `FchServDesde`/`FchServHasta`) en comprobantes de concepto 2 o 3 (servicios); iTRAFFIC factura con concepto 2. [código + datos]
- `FacturaElec_FromVenta`: sin config `FCHVTOPAGORVA` manda la fecha del día; con `FCHVTOPAGORVA = .T.` manda `factura.Fec_vto` (vencimiento de la factura). Cuenca la tiene en `.T.`, por eso viajan vencimientos viejos y ARCA rechaza (10036). [código + datos]
- Opciones: corregir el vencimiento en cada factura antes de enviar, o apagar `FCHVTOPAGORVA` para que siempre informe la fecha del día (afecta a todas las facturas). [código; decisión pendiente del cliente]

## Softur.Serenity consultado
- `ScriptsBD/Sp/FacturaElec_FromVenta.sql` (bloque FCHVTOPAGORVA, FchServDesde/Hasta desde fec_sal/fec_fin de la reserva).
