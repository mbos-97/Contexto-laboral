# Percepción IIBB — Cuenca: reserva IOW797 no percibe (parte 2)

**Fecha:** 2026-11-26
**Estado:** Diagnosticado en la base de Cuenca (sólo lectura vía navegador). No se modificó nada.

## Hallazgos
- Cliente 12160: RI, solapa IIBB con concepto `IA1` = PERCEPCION IIBB 3.31% (`tiporet`). Configuración del cliente correcta. [datos]
- Reserva IOW797 (id 604641): campo **Procedencia** (`reserva.Tipocont`, `parame` TIOC) = `T` "TRANSPORTE CUENCA DEL PLATA". [datos]
- Cuenca tiene `PERCEPCONMARCARVA=.T.`: el SP de factura sólo calcula la percepción si la Procedencia es `P` y el cliente es RI/RS. Con `T` no percibe. [código + datos]
- Las 3 facturas pre-generadas (FAC A, nro 0, monedas B/D/P) tienen `Percepcionib` 0. La percepción se calcula sólo en la de pesos. [datos]
- `PERCEPIBSOLOSINLEGAJO&&` está anulada (el sufijo && la desactiva); `PERCEPCUEN`, `VALIDAIMPORTEMIN` y `LPERCSOBREGRAV` están en .T. [datos]
- Para que perciba: Procedencia `P` en la reserva y volver a generar la factura (si `T` es correcta, el comportamiento es el esperado). [hipótesis: no se probó]

## Softur.Serenity consultado
- `Softur.Serene.Model/Modules/E_Ventas/Entities/ReservaRow.generated.cs` (Tipocont = Procedencia, parame TIOC).
- `ScriptsBD/Sp/iReserva_FacturaCreateUpdatexIdxMoneda.sql` (bloque de la percepción IIBB).
