# Botones "Generar campo CompositeKey" y "Proyectar Tarifa" (grilla de tarifas de servicios)

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general)
- **Actualiza a:** Complementa [2026-12-09-tarifa-proyectada-servicios-y-hoteles.md](2026-12-09-tarifa-proyectada-servicios-y-hoteles.md)

## Objetivo
Explicar para qué sirven los botones "Generar campo CompositeKey" y "Proyectar Tarifa" de la pantalla ServiciosPreciosyCostos (Cost_ser).

## Estado final
Terminado (análisis de código). No probado en una base real.

## Decisiones y por qué
- **Generar campo CompositeKey**: se ve con el permiso `B_Tarifas:Cost_ser:CompositeKey`. Recorre **toda** la tabla `cost_ser` (no sólo lo filtrado) y recalcula `CompositeKey` = hash de servicio + fechas de servicio + fechas de venta + categoría + prioridad + `servicio.cod_aer`. No muestra mensaje al terminar. [código]
- El `CompositeKey` agrupa las filas de una misma tarifa (una por rango de pax / días): al guardar se recalcula y la grilla "Precios por Rango de Pax" carga las filas con la misma clave; al borrar una, se borran las hermanas. Los importadores (`IImport_Cost_Ser*`) lo dejan vacío ("falta regenerar campo"): para eso es el botón, herramienta de mantenimiento/soporte. [código]
- Diferencia: al guardar desde la pantalla el hash no incluye `cod_aer`; el botón sí lo incluye (igual que la migración de 2017). [código]
- **Proyectar Tarifa**: se ve con config `PROYECTARBUTTON`. Toma las tarifas que muestra la grilla según el filtro (todas, no las tildadas), pide Fecha desde/hasta, nueva prioridad e incremento %, y ejecuta `iProyectar_Tarifas`: copia cada tarifa con las nuevas fechas de servicio y la nueva prioridad. Los precios quedan iguales (el % no se aplica) y la copia conserva el `CompositeKey` de la original. [código]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/B_Tarifas/Cost_ser/Cost_serGrid.ts`, `Cost_serEndpoint.generated.cs` (GeneraCompositeKey, ProyectarTarifas), `Cost_serService.generated.cs` (save/delete por CompositeKey).
- `Modules/B_Tarifas/Cost_ser/ProyectarTarifas/` (Services, RQ, Form, PickerDialog).
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iProyectar_Tarifas.sql`, `IImport_Cost_Ser*.sql`, migraciones `DefaultDB_20171023_*CompositeId*` y `DefaultDB_20261214_121000_TarifasProyectadasClavePropia`. Tabla `cost_ser`.
