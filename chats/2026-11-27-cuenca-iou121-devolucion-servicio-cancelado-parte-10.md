# Cuenca IOU121: ¿recostear el 009 limpia la comisión residual? (parte 10)

**Fecha:** 2026-11-27
**Estado:** Respondido desde el código; no se probó ni modificó nada.

## Hallazgos
- Recostear el 009 no es lo indicado: el recosteo recalcula el ítem desde la tarifa (TA, 85.067,87 neto por pax) y le volvería a poner venta a un servicio cancelado; podría sumar en la facturación en vez de devolver. [código + hipótesis]
- Lo que pone todo en cero es **cambiar el Estado del ítem a un estado de cancelación** (parame `RVCA`): al cambiar `Estadoope` el editor del ítem pone en 0 costo, venta, comisión (`Comision`/`Comisionl`), descuentos, impuestos, Xp_* y los conceptos de `Det_rvah`/`Det_rvac`. El 009 quedó con `Comisionl = −85.067,87`, o sea no pasó por ese blanqueo (o se recalculó después). [código]
- Propuesta: abrir el 009, cambiar el estado a otro y volver a CX para que dispare el blanqueo, verificar Comisión = 0 y guardar; después el Ajuste de precio en Pesos debería tomar 282.000. Requiere OK de la usuaria antes de guardar. [hipótesis]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEditorDialog.ts` (`Estadoope.changeSelect2`, parame RVCA/RVSP, blanqueo de importes).
- `Rate.Engine/Rate.Engine/Engines/Services/Recosteo/RecosteoService.cs`.
