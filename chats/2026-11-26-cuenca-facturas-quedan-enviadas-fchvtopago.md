# Cuenca: facturas que quedan en estado "Enviada" (AFIP rechaza por FchVtoPago)

**Fecha:** 2026-11-26
**Estado:** Diagnosticado (sólo lectura en la base de Cuenca). Sin cambios.

## Hallazgos
- Estado "Enviada" en la grilla de facturación (SP `isp_FacturacionTop100`): `Emitida = 1` y `Nro_fact = 0`. Se mandó a la cola fiscal (`cachefiscal` → `AfipFeCabReq`) pero no volvió número/CAE. "Con error" = `Tipo_pago = 'ERR'`. [código]
- Si AFIP aprueba, `Factura_updatefromafipfecab` graba sucursal, número, CAE y fecha. Si rechaza (`Resultado = 'R'`), la factura queda "Enviada". [código]
- En Cuenca el 26/11 todas las "Enviadas" (IP6981, IP6983, IP7074, IP7161, IP7181, IP7230, IP7231, IP7324, IOZ570, IP7310, IP7433) tienen **Fec_vto** (vencimiento de pago) **anterior** a la fecha de factura 26/11; la que salió bien (IP7518, nro 20316) tiene Fec_vto 26/11. [datos]
- Log de IOZ570: AFIP rechazó con **código 10036 "El campo FchVtoPago no puede ser anterior a la fecha del comprobante"** (concepto 2, servicios). [datos]
- Solución: al facturar, poner la fecha de vencimiento de pago igual o posterior a la fecha de factura (el wizard tiene `FchVtoPago`, que actualiza `factura.Fec_vto`) y reenviar. Puede hacer falta limpiar operaciones sin resolver (`iFacturacionUnresolveOper`). [código; no probado]
- AFIP también avisa (observación, no rechazo) código 10245: Condición frente al IVA del receptor obligatoria por RG 5616. [datos]
- Log por factura: `FacturacionElectPorLotesService.FacturaLog` (SP `iFacturacionLog`) muestra AfipFeCabReq, afipFEDetRequest, AfipObservEventResponse, cachefiscal. [código]

## Softur.Serenity consultado
- `ScriptsBD/Sp/isp_FacturacionTop100.sql` (estados), `Factura_updatefromafipfecab.sql`, `FacturaElec_FromVenta.sql`.
- `Softur.Serene.Web/Modules/F_Clientes/FacturaWizard/FacturacionElectPorLotesService.generated.cs` (envío, FchVtoPago, FacturaLog, UnresolveOps).
- `Softur.Serene.Model/Modules/F_Clientes/Entities/AfipfecabreqRow.generated.cs`, `FacturaRow.generated.cs`.
