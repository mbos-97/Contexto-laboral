# Cuenca IOU121: por qué se facturó a 84.500 y hoy vale 94.000 (parte 3)

**Fecha:** 2026-11-26
**Estado:** Explicado (sólo lectura).

## Hallazgos
- Tarifas de EXC GRAN AVENTURA (`Cost_ser`, cod_serv 5158) en pesos para el 15/10/2026: [datos]
  - id 121496, prioridad "1", 01/01/2026–31/12/2027, venta neta 76.470,59 → **84.500 final** (lo que se facturó el 12/08 por pax).
  - id 121358, prioridad **TA**, 01/09/2026–31/12/2027, costo 73.000, venta neta 85.067,87 → **94.000 final**. Es la que usa hoy el ítem 007 (prioridad TA).
- Al cancelar 1 pax se modificó el servicio y el ítem 007 se recalculó con la tarifa vigente (121358), subiendo de 84.500 a 94.000 por pax. [datos + hipótesis sobre el momento de carga de la tarifa 121358]
- Para no repreciar, el 007 debería conservar el precio facturado (venta neta 3 × 76.470,59) o usar "Bloquea modif. costo"/precio manual. [hipótesis]
- Hay muchas tarifas por prioridad (TA, MO, KM, Tr, GR, PD, 1…): la que se aplica depende de la prioridad del ítem/reserva. [datos]

## Softur.Serenity consultado
- Entidad `Cost_ser` (B_Tarifas): Fec_desde/hasta, Vta_desde/hasta, Precio_net, Precio_vta, Prioridad, Cod_cat.
- `Det_rva` (Prioridad, Costol, Vental, Ganancia1, CantPax, Basepax).
