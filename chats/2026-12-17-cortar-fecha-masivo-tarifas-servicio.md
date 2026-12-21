# Cortar vigencia masiva de tarifas de servicio ("Cortar Fecha")

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Saber si hay forma de cortar la vigencia de muchas tarifas de servicio a la vez, como en hotelería.

## Estado final
Terminado (análisis de código). No probado en una base real.

## Decisiones y por qué
- Existe el botón **"Cortar Fecha"** en la grilla de tarifas de servicios (Cost_ser), visible con config `CORTARFECHABUTTON` = `.T.`. Toma todas las tarifas que muestra la grilla según el filtro (no las tildadas), pide una fecha y ejecuta `spCortarFecha`. [código]
- Qué fecha corta: por defecto `Vta_hasta` (venta hasta); con config `LCORTAXFECHAVIGENCIA` = `.T.` corta `Fec_hasta` (vigencia del servicio). El mensaje de confirmación siempre dice "fecha de venta hasta". [código]
- Hotelería: botón "Cortar Fecha Hotel" con `CORTARFECHAHOTELBUTTON`, SP `spCortarFechaHotel`; mismo esquema, con `LCORTATARIFHTLXVIG` para cortar `Fec_hasta`. [código]
- Ambos SP se crean por migración (2025-01 y reajuste 2026-12-14). No crea tarifa nueva ni valida que la fecha quede dentro de la vigencia; la grilla no se refresca sola al terminar. [código]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/B_Tarifas/Cost_ser/Cost_serGrid.ts`, `Cost_serEndpoint.generated.cs` (CortarFecha), `Cost_ser/CortarFecha/` (Form, PickerDialog, Request).
- `Modules/B_Tarifas/Costohtl/CostohtlGrid.ts`, `Costohtl/CortarFecha/`.
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/spCortarFecha.sql`, `spCortarFechaHotel.sql`, migraciones `DefaultDB_20250123_172700_AjusteSP`, `DefaultDB_20250124_155600_AjusteSP`, `DefaultDB_20261214_142900_AjusteSP`. Tablas `cost_ser`, `costohtl`, `Config`.
