# Cuenca: cómo corregir el vencimiento de pago desde iTRAFFIC (parte 4)

**Fecha:** 2026-11-26
**Estado:** Respondido desde el código; no se verificó en la pantalla de Cuenca (navegador cerrado).

## Hallazgos
- El asistente de Facturación (solapa "Detalles a facturar") tiene el campo **"Fecha Vto. Pago"** (`FchVtoPago`); si se completa, al facturar hace `UPDATE factura SET Fec_vto = ...` antes de enviar a ARCA. Vale para facturar total, parcial y manual. [código]
- El campo viene **oculto por defecto** (`VisibleFromTraduction(false)`): se muestra por traducción/configuración de pantalla; si en Cuenca no aparece, hay que habilitarlo. [código]
- Si el campo queda vacío no se toca `Fec_vto`. Alternativa: regenerar la factura el mismo día del envío (queda `Fec_vto` = hoy). [código]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/F_Clientes/FacturaWizard/FcaturacionWizardForm.cs` (FchVtoPago), `FacturacionElectPorLotesService.generated.cs` (l. ~231 y ~441), `FacturarRequest.cs`, `FacturarParcialRequest.cs`, `FacturarManualRequest.cs`.
