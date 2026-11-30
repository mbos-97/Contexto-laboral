# Cuenca IOU121: devolver 94.000 con "Ajuste de precio" (parte 6)

**Fecha:** 2026-11-27
**Estado:** Respondido; no se ejecutó en la reserva (sólo lectura vía navegador).

## Hallazgos
- La usuaria pregunta por un ajuste de precio general en vez de tocar el ítem 007. [decisión]
- Existe el botón **Ajuste de precio** en la grilla de servicios de la reserva: abre "Liquidación a la que se quiere llegar", se carga el **Total final** deseado y crea un eventual "AJUSTE DE PRECIO" (texto config `TEXTOAJUSTEPRECIO`) por la diferencia, con selector de servicio ajustado y concepto del desglose. Permite destildar "Usar la moneda de la reserva" y elegir moneda: suma sólo los ítems con esa `Monedaventa`. [código]
- IOU121 hoy (leído en cuenca.itraffic.com.ar): ítems en pesos 001, 004 (venta 0), 007 (3 pax, TA, Vental 255.203,62 → 282.000 final) y 009 (CX, ~0). El 008 tiene `Esajuste=1` pero es un traslado operativo con venta 0, no un ajuste de precio. [datos]
- Para N/C de 94.000: Ajuste de precio en **Pesos**, Total final **244.000** → eventual de −38.000 final (−34.389,14 neto, gravado 10,5%), servicio ajustado 007; luego regenerar la N/C (338.000 − 244.000). Ventaja: el 007 queda con su tarifa y no hay que bloquear recálculo. [código + cálculo; no probado]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaDialog.ts` (AjustePrecio, AjusteCosto).
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/AjustePrecio/AjustePrecioForm.cs` y `AjustePrecioDialog.ts`.
- `Softur.Serene.Model/Modules/E_Ventas/Entities/Det_rvaRow.generated.cs` (Esajuste, Descuento).
- Servicio `Services/E_Ventas/Det_rva/List` (lectura) para la reserva 599501.
