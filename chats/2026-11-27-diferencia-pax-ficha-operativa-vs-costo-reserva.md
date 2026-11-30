# Diferencia de pasajeros: ReservasList (Ficha Operativa) vs CostoReserva_ListtoList — EXC GRAN AVENTURA

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Cuenca del Plata (iTRAFFIC receptivo)
- **Actualiza a:** No aplica

## Objetivo
Explicar por qué no coincide la cantidad de pasajeros entre el export ReservasList (planning / ficha operativa) y el de Costos de Reserva, para la excursión EXC GRAN AVENTURA (plannings 10449 a 11499, 10890, 13820).

## Estado final
Terminado (diagnóstico con los datos de los dos exports; no se modificó nada).

## Decisiones y por qué
- Cruce por planning (ReservasList.Planning = CostoReserva.Iddet_Rvah) y por reserva. [dato]
- Causas encontradas: [dato]
  1. Rango de fechas distinto: Costos incluye plannings 11500 (16/11) y 13542 (17/11), que no están en ReservasList (7 reservas, 192 pax).
  2. Proveedor distinto: Costos sólo trae LA GRAN AVENTURA NAUTICA. El planning 11496 (vehículo SERVICIOS AERONAUTICOS DEL NEA, 22 reservas, 147 pax) y el 10890 (BUS MAC FOZ, EG7412) no aparecen en Costos.
  3. 12 reservas del planning 10449 (IOW032, IP2492, IP6843, etc., 45 pax) no figuran en Costos.
  4. Costos toma los pax del ítem de la reserva y ReservasList los asignados a esa línea del planning. En grupos difieren mucho (IP3800: 2 vs 19; GR6148: 8 vs 42; IP6668: 16 vs 44).
  5. Costos repite los pax en cada línea de costo del mismo servicio (IP6666 33+33, con una línea LI; GR6149 10+10; IP5864), así que sumarlos duplica.
- Totales: ReservasList 220 filas, 1084 ADU + 2 CHD; Costos 193 filas, 1332 ADU + 4 CHD. [dato]

## Archivos, tablas y objetos relevantes
- Softur.Serenity consultado: `Softur.Serene.Web/Modules/Z_Reportes/CostosReserva_List/` (CostoReserva_ListService.cs usa el SP `StoreProcedureKeys.CostoReserva`; columnas Can_adu, iddet_rvah en CostoReserva_ListColumns.cs). El export ReservasList_ se genera desde `Modules/J_Receptivo/FichaOperativa/FichaOperativaEndpoint.cs`. [código]
- El SP de costos no está en el repo (está en la base).

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
- Excel por COM se colgó al abrir los exports. Se leyó el XML del xlsx desde PowerShell. Quedó un proceso EXCEL oculto (no se pudo cerrar desde acá).

## Riesgos
- No se confirmó en el SP de dónde sale exactamente Can_adu (ítem o reserva).

## Pendientes
No aplica.

## Cómo validar
- Filtrar ambos reportes por el mismo rango de fechas (01/11 a 15/11) y el mismo proveedor, y comparar por reserva. Contar una sola línea por reserva+servicio en Costos.

## Datos que pueden quedar viejos
- Conteos de filas y pax de arriba (foto al 2026-11-27).
