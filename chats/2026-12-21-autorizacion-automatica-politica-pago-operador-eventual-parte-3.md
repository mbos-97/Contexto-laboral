# AUT automática por política de pago: qué fecha toma

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC / Softur.Serenity
- **Actualiza a:** [2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-2.md](2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-2.md)

## Objetivo
La usuaria planteó que la AUT se crea por la fecha del ítem, no la de la reserva. Verificar en el código.

## Estado final
Completo. Sin cambios.

## Decisiones y por qué
- `ipayment_CreateUpdate.sql` (último cambio `4a46029fe5`, 2024-04-19), líneas 218/256 y 293/337: fecha de pago = `reserva.fec_sal` − Cantdias; si queda antes de `reserva.fec_rva`, toma `fec_rva`. No usa `det_rva.in_` (sólo para contar noches). Con `VENCNEGATIVOXFEC_RVA = .T.` calcula desde `fec_rva` con tope en `fec_sal`. `[código]`
- Una AUT por operador + fecha + moneda (`iAutoriza_GeneratFromDet_rvapayment`): con la fecha de salida de la reserva, todos los ítems de un operador caen en la misma AUT por porcentaje de la política. `[código]`
- En la DI0004 salida de la reserva e in del ítem coinciden (30/01/2026); la fecha no es la causa de que no se haya generado: lo es el operador (cod 40 sin política). `[datos]`

## Cambios hechos
- Ninguno.

## Riesgos
- Si el cliente necesita la fecha por ítem, es un cambio de desarrollo en `ipayment_CreateUpdate`. `[hipótesis]`

## Pendientes
- [ ] Ninguno.

## Cómo validar
1. Reserva con dos ítems del mismo operador en fechas distintas → ambos pagos con la misma fecha (salida − días).

## Datos que pueden quedar viejos
- Lógica del SP — (foto al 2026-12-21)
