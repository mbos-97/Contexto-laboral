# Cuenca IOU121: la devolución del servicio cancelado da ARS 56.000 y no 94.000

**Fecha:** 2026-11-26
**Estado:** Diagnosticado (sólo lectura). Pendiente que la usuaria confirme qué servicio se canceló realmente.

## Hallazgos
- Reserva IOU121 (id 599501, moneda D). Factura A 3-16733 del 12/08/2026 en pesos: ARS 338.000 (neto 305.882,35 + IVA 10,5%), facturó el ítem **007 EXC GRAN AVENTURA** (USD 289,66) + 002 P105 (exento, en factura USD aparte). [datos]
- Servicios hoy: **007 EXC GRAN AVENTURA sigue activo (AR)** con venta USD 289,66 / ARS 255.203,62 neto (cambio 0,001135 ≈ 881); **009 EXC GRAN AVENTURA está cancelado (CX) pero con venta 0**. [datos]
- La N/C pre-generada (id 1682901, 25/11) es por ARS 56.000 = 338.000 facturado − 282.000 (255.203,62 × 1,105) del ítem 007 vigente. No sale del servicio cancelado: es diferencia de cambio del 007 (facturado a ≈1.056 ARS/USD, hoy en la reserva a ≈881). [datos]
- El servicio cancelado (009) no aporta nada a la devolución porque tiene venta 0; el que se facturó (007) sigue activo. Para devolver 94.000, el 007 tendría que quedar en ARS 244.000 final (neto 220.814,48) o cancelarse el 007 y cargar la penalidad. [hipótesis]
- Log por factura (`FacturaLog`) muestra las líneas DET_RVAC con ítem, tarifa e importe facturado: útil para ver qué ítems entraron en cada factura. [datos]

## Softur.Serenity consultado
- `E_Ventas/Entities/Det_rvaRow.generated.cs` (Venta, Vental, Monedaventa, Cambioventa, Estadoope, Item_origen).
- `F_Clientes/FacturaWizard/FacturacionElectPorLotesService.generated.cs` (FacturaLog).
