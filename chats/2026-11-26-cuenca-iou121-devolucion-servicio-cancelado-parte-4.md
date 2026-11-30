# Cuenca IOU121: cómo llegar a una devolución de 84.500 (parte 4)

**Fecha:** 2026-11-26
**Estado:** Respondido; no se ejecutó ni probó.

## Hallazgos
- Para N/C de 84.500: el ítem 007 (3 pax) tiene que quedar a precio facturado = venta neta 229.411,76 (3 × 76.470,59) → 253.500 final con IVA 10,5%; 338.000 − 253.500 = 84.500. [datos + cálculo]
- Pasos: cargar ese precio a mano en el ítem 007 y evitar que se recalcule (el ítem tiene marcas `calculaventa` / `BloqueaModifcosto` en `Det_rva`), guardar y regenerar la N/C (la pre-generada 1682901 por 56.000 se rehace). [código; no probado en la UI]
- Alternativa: que recalcule con la tarifa prioridad "1" (id 121496) cambiando la prioridad del ítem. [hipótesis]

## Softur.Serenity consultado
- `E_Ventas/Entities/Det_rvaRow.generated.cs` (calculaventa, BloqueaModifcosto, Vental, Ivavental).
