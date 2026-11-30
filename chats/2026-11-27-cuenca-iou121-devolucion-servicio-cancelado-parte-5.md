# Cuenca IOU121: cómo llegar a una devolución de 94.000 (parte 5)

**Fecha:** 2026-11-27
**Estado:** Respondido; no se ejecutó ni probó.

## Hallazgos
- La usuaria define que hay que devolver ARS 94.000 (el valor actual por pax), no 84.500. [decisión]
- Para N/C de 94.000: el ítem 007 (3 pax) tiene que quedar en 338.000 − 94.000 = **244.000 final** = venta neta **220.814,48** + IVA 10,5% 23.185,52 (81.333,33 final por pax). [cálculo]
- Pasos: precio manual en el 007, bloquear recálculo (`calculaventa` / `BloqueaModifcosto`), guardar y regenerar la N/C (la 1682901 de 56.000 se rehace). [código; no probado en la UI]
- Implica devolver 9.500 más de lo que pagó ese pax (84.500) y que los 3 restantes queden por debajo del precio facturado. [cálculo]

## Softur.Serenity consultado
- Ninguno nuevo (ver partes 1 y 4: `E_Ventas/Entities/Det_rvaRow.generated.cs`).
