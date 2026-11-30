# Cuenca: revertir FCHVTOPAGORVA (parte 5)

**Fecha:** 2026-11-26
**Estado:** Respondido desde el código. No se verificó en la base de Cuenca.

## Contexto
- `FCHVTOPAGORVA` se activó hace meses en Cuenca a pedido de una auditoría contable (acordado con Sistemas y Tesorería de Cuenca) para informar el vencimiento de la factura. Tesorería dio el OK para revertirlo. [cliente]

## Hallazgos
- Con la config apagada (cualquier valor distinto de `.T.` o sin registro), `FacturaElec_FromVenta` manda a ARCA `FchVtoPago` = fecha del día del envío. La fecha del comprobante (`CbteFch`) sale de `factura.Fec_fact`, que en la práctica es igual o anterior al envío, así que el rechazo 10036 no vuelve. [código]
- Hay que reenviar las facturas que ya quedaron "Enviada". Si alguna no sale, puede hacer falta limpiar operaciones sin resolver (`iFacturacionUnresolveOper`). [código; no probado]
- Efecto colateral: ARCA deja de recibir el vencimiento real de la factura (`Fec_vto`) en todas las facturas, que era justamente lo que pidió la auditoría. [código]

## Softur.Serenity consultado
- `Softur.Serene/Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/FacturaElec_FromVenta.sql` (l. 240-244, 268, 277-278, 312-317).
