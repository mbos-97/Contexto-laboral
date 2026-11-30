# "Cupo Disponible" de la tarifa de servicio es sólo informativo

## Objetivo
Confirmar si el tilde `Cost_ser.CUPO` afecta el manejo de cupos de servicios.

## Hallazgos
- No interviene en cupos (`bloserv`) ni en reservas: no hay lógica que lo lea para descontar o validar lugares. `[código]`
- Sólo se guarda (también en el historial `Cost_serhist`, y se copia al clonar tarifas) y se informa en el listado de tarifas para web/API `TarifaServ_ListSmart`, vía `Servicio_jSonFacility`: código "CUPO" con valor "DISPONIBLE" (tildado) o "A REQUERIR" (sin tildar). `[código]`
- Cambiar el rótulo con `Db.Cost_ser.CUPO.DisplayName` no altera ese texto del JSON. `[código]`

## Fuentes consultadas (Softur.Serenity)
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Func/Servicio_jSonFacility.sql (línea ~97)
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/TarifaServ_ListSmart.sql
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/Cost_serhist_CreateUpdate.sql, Sp_Clon_Tarif_exist_Srv.sql
