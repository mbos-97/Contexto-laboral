# Error "Subquery returned more than 1 value" al proyectar tarifas en forma masiva

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta de la usuaria, sin cliente nombrado)
- **Actualiza a:** Complementa [2026-12-17-botones-compositekey-y-proyectar-tarifa.md](2026-12-17-botones-compositekey-y-proyectar-tarifa.md)

## Objetivo
Explicar por qué el botón "Proyectar Tarifa" da "Error en la proyección de tarifas: Subquery returned more than 1 value..." al proyectar varias tarifas.

## Estado final
Causa identificada en código. No probado en base real; falta corrección de desarrollo.

## Decisiones y por qué
- `iProyectar_Tarifas` inserta todas las tarifas filtradas en **un solo INSERT ... SELECT**. [código]
- El trigger `cost_ser_INSERT` (AFTER INSERT, vigente desde migración 2020-09-14) está escrito para una fila: hace `IF ((SELECT Vtamon_adu FROM INSERTED) IS NULL)` y similares. Con más de una fila en INSERTED, esa subconsulta devuelve varios valores y SQL corta con ese error; se hace rollback y no se proyecta nada. [código]
- Con una sola tarifa en la grilla funciona; con 2 o más falla siempre. [hipótesis: deducido del código]
- Salida inmediata: filtrar hasta dejar una tarifa por vez. Solución definitiva (desarrollo): reescribir el trigger por conjunto (`UPDATE c SET ... = ISNULL(...,0) FROM cost_ser c JOIN inserted i ...`) o que el SP inserte fila por fila. El trigger además sólo corrige la primera fila (`top 1 @id`). [código]
- Aplica también a cualquier otro alta masiva en `cost_ser` (ej. `Sp_TarifasProyectadas`, importadores) si insertan varias filas en un mismo INSERT. [hipótesis]

## Softur.Serenity consultado
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Triggers/cost_ser_INSERT.sql`, `Scripts/DefaultDB_20180518_110600_Trigger_Cost_Ser.sql`, migración `DefaultDB_20200914_111500_AjusteTrigger.cs`.
- `ScriptsBD/Sp/iProyectar_Tarifas.sql`. Tabla `cost_ser`.
