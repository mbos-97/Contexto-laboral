# Por qué faltan 12 reservas del planning 10449 en CostoReserva

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Cuenca del Plata (iTRAFFIC receptivo)
- **Actualiza a:** [2026-11-27-diferencia-pax-ficha-operativa-vs-costo-reserva.md](2026-11-27-diferencia-pax-ficha-operativa-vs-costo-reserva.md)

## Objetivo
Explicar la causa 3: 12 reservas del planning 10449 (01/11) están en ReservasList y no en CostoReserva.

## Estado final
Hipótesis fuerte, sin confirmar en el SP.

## Decisiones y por qué
- Las 12 son reservas de agencias con paquete de varios días (P105/P101, Fecha Fin 02 o 03/11, arribo 31/10). Las 9 que sí cruzan son OL de un solo día, que empiezan el 01/11. [dato]
- Causa probable: el filtro "Fecha In desde" del reporte de costos se aplica sobre el inicio de la reserva, no sobre la fecha del servicio. Las reservas que empiezan antes del 01/11 quedan afuera aunque la excursión sea el 01/11. [inferencia]
- Es la misma lógica que deja afuera reservas cuyo paquete empezó antes del rango en los demás días; en 10449 se nota porque es el primer día del filtro. [inferencia]

## Archivos, tablas y objetos relevantes
- `Modules/Z_Reportes/CostosReserva_List/CostoReserva_ListRequest.cs`: filtros fec_rva, fec_Sal, fec_Venc, fec_In, fec_fac, que se pasan al SP `StoreProcedureKeys.CostoReserva` (no está en el repo). [código]

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si el SP filtra por otra fecha, la causa es distinta.

## Pendientes
No aplica.

## Cómo validar
- Volver a sacar CostoReserva con Fecha In desde 25/10 y ver si aparecen IOW032, IP6843, etc. con Iddet_Rvah 10449.

## Datos que pueden quedar viejos
- 12 reservas / 45 pax faltantes (foto al 2026-11-27).
