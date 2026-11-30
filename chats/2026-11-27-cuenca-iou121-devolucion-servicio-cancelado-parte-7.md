# Cuenca IOU121: el file tiene más ítems; el ajuste en pesos no los toca (parte 7)

**Fecha:** 2026-11-27
**Estado:** Verificado en la base (sólo lectura vía navegador). Ajuste no ejecutado.

## Hallazgos
- Ítems: 002 paquete **P105 PREMIUN X IGR** en USD (4 pax, total USD 288 exento), que incluye hotel 001, traslados 003/006 y excursiones 004/005/008 con venta 0. En pesos sólo tiene precio el 007 Gran Aventura (3 pax, 282.000); 009 CX. [datos]
- Facturas: A 16733 (12/08) **ARS 338.000** = Gran Aventura en pesos; A 18708 (12/10) **USD 288** = paquete, que coincide con lo vigente (sin diferencia). N/C pre-generada 1682901 ARS 56.000, no emitida. [datos]
- El Ajuste de precio con moneda **Pesos** suma sólo ítems con `Monedaventa = P` → toma 282.000 y no toca el paquete en USD. Con "Usar la moneda de la reserva" (USD) mezclaría paquete + 007 en dólares: no usar. [código + datos]
- El paquete sigue con 4 pax: correcto si el pax cancelado sólo dejó la excursión. [hipótesis]

## Softur.Serenity consultado
- `AjustePrecioDialog.ts` (filtro por `Monedaventa`). Servicios `E_Ventas/Det_rva/List` y `F_Clientes/Factura/List` (lectura) para la reserva 599501.
