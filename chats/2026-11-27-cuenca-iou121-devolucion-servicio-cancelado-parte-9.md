# Cuenca IOU121: prueba de moneda en Ajuste de precio (parte 9)

**Fecha:** 2026-11-27
**Estado:** Probado en el diálogo sin aceptar ni guardar (la reserva quedó igual, 9 ítems). La usuaria pidió no modificar sin su OK.

## Hallazgos
- Con "Usar la moneda de la reserva" (USD): actual USD 608,07 = paquete 288 exento + 007 289,66 + IVA transporte 30,41; comisión 36. [datos]
- Con moneda **Pesos**: actual **376.000** (no 282.000): bruto 255.203,62, **Comisión −85.067,87**, IVA transporte 26.796,38. La comisión negativa sale del ítem **009 cancelado**, que conserva `Comisionl = −85.067,87` (1 pax a tarifa TA) con venta 0. [datos]
- Con ese residuo el cálculo del diálogo no cierra: Total final 244.000 → eventual −123.067,87; 338.000 → −29.067,87; y el eventual arrastraría la comisión −85.067,87. **No usar Ajuste de precio en Pesos en esta reserva** mientras el 009 tenga ese residuo. La facturación/N/C no lo toma (la N/C dio 56.000 = 338.000 − 282.000). [datos]
- Alternativas: (a) precio manual en el 007 a 220.814,48 neto (244.000 final) bloqueando recálculo; (b) eventual manual en pesos por −34.389,14 neto + IVA transporte 10,5% = −38.000; (c) limpiar la comisión residual del 009 (soporte) y recién ahí usar el Ajuste en Pesos. [hipótesis]
- El 007 está en concepto 4 "Grav. Transporte" (IVA transporte 10,5%), no gravado terrestre. [datos]

## Softur.Serenity consultado
- `AjustePrecioDialog.ts` (suma por `Monedaventa`, incluye comisión de ítems cancelados) — comportamiento visto en el sitio.
