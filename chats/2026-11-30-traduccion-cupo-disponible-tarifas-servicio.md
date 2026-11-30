# Traducciones del campo "Cupo Disponible" (tarifas de servicio)

## Objetivo
Ubicar la traducción que hace visible el campo "Cupo Disponible" de las tarifas de servicio y la que cambia su rótulo.

## Estado
Claves ubicadas en el código. No se cambió nada en iTRAFFIC (no se pudo ver la pestaña abierta: Claude in Chrome sin grupo de pestañas de esta sesión).

## Hallazgos
- Campo `CUPO` (bool) de `Cost_serForm`, categoría "Otros datos" (colapsable), default "Cupo Disponible", oculto por defecto (`VisibleFromTraduction(false)`). `[código]`
- Visible: `Db.Cost_ser.CUPO.Visible` = `true` (en el json del repo ya figura así). `[código]`
- Rótulo: `Db.Cost_ser.CUPO.DisplayName` = nuevo nombre. `[código]`
- Clave armada como `Db.{Entidad}.{Propiedad}.DisplayName` (entidad = nombre del archivo sin Form/Row/Columns). `[código]`
- Las traducciones se leen al iniciar el sitio: puede hacer falta refrescar/reiniciar. `[hipótesis]`

## Fuentes consultadas (Softur.Serenity)
- Softur.Serene.Web/Modules/B_Tarifas/Cost_ser/Cost_serForm.generated.cs (CUPO)
- Softur.Serene.Web/Modules/Common/DisplayNameFromTraductionAttribute.cs
- Softur.Serene.Web/App_Data/texts/user.texts.invariant.json
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/Cost_serhist_CreateUpdate.sql (columna cost_ser.CUPO)
