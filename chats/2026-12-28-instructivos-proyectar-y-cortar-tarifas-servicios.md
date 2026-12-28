# Instructivos: tarifas proyectadas y corte de tarifas en Servicio: Costos y Precios

- **Fecha:** 2026-12-28
- **Proyecto / cliente:** iTRAFFIC (capturas y configs tomadas de TSA)
- **Actualiza a:** No aplica

## Objetivo
Armar dos instructivos con marca Softur: uno de uso para el usuario y otro interno con las configs y parámetros a cargar.

## Estado final
Terminado. En `Trabajo/Entregables` (Word y PDF, 4 páginas cada uno):
- `Instructivo - Proyectar y cortar tarifas de servicios (marca Softur)`
- `Instructivo interno - Configurar proyeccion y corte de tarifas (marca Softur)`

## Decisiones y por qué
- El de usuario es genérico (sin nombre de cliente); el interno toma TSA como base de referencia. [hipótesis]
- Se documentan las dos formas de proyectar: botón de la grilla y pestaña Tarifas Proyectadas. [código]

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene.Web/Modules/B_Tarifas/Cost_ser/`: `Cost_serGrid.ts` (botones), `CortarFecha/`, `ProyectarTarifas/`, `Cost_serEndpoint.generated.cs`, `Cost_serService.generated.cs`; `Costser_vigencias/`; `TarifaServ_ListSmart/TarifaServ_ListSmartPickerDialog.ts`.
- SP en `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/`: `iProyectar_Tarifas`, `spCortarFecha`, `spCortarFechaHotel`, `Sp_TarifasProyectadas`, `Itraffic_ValidEnt`, `iCost_Ser_GetDetRva`; trigger `cost_ser_INSERT`. Tablas `cost_ser`, `costser_vigencias`, `Config`, `parame`.
- Migraciones 20261211120000, 20261214121000, 20261214142900, 20261228120000 y 20261228130000.

## Hallazgos
- Configs: `CORTARFECHABUTTON`, `PROYECTARBUTTON`, `TARIFASPROYECTADAS` = `.T.`; `PRIORIDADPROYECTADA` = `TP`; parámetro `TPRI` con código `TP`. [código] [datos]
- `GENERARVIGENCIAS` sólo actúa en hoteles. `LCORTAXFECHAVIGENCIA` = `.T.` hace que el corte cambie Fec. Hasta en vez de Vta. Hasta (no está en TSA). [código]
- Los botones toman todas las tarifas de la página visible de la grilla, no una selección. [código]
- El botón Proyectar duplica si se repite y la copia conserva Vta. Desde/Hasta de la original. [código]
- Desde la pestaña, la proyectada se recalcula al grabar la original (prioridad TP fija). [código]
- Los servicios de corte y proyección piden sólo permiso de Lectura de Cost_ser. [código]

## Cambios hechos
Sólo los documentos. No se guardó nada en TSA: las capturas de confirmación se respondieron con "No" y la grabación estaba bloqueada en la pestaña usada.

## Errores y cómo se resolvieron
- El grupo de pestañas de Claude en Chrome no ve las del usuario: el usuario pasó la URL de TSA.
- PowerShell: comillas escapadas dentro de `$( )` en un string rompen el script; se arman antes en variables. `H` es alias de Get-History: no usarlo como nombre de función.

## Riesgos
- Con `PROYECTARBUTTON` activa, la lupa "Búsqueda de Tarifas de Servicio" del ítem de reserva llama a la proyección sin fechas ni prioridad al presionar OK; por el código daría error y no tomaría la tarifa. [hipótesis, no probado en pantalla]
- Si se graba a mano una proyectada de la pestaña pierde `AbrevExterno` y la próxima grabación de la original genera otra. [código, no probado]

## Pendientes
- [ ] Probar en TSA la lupa de tarifas del ítem de reserva con `PROYECTARBUTTON` activa.
- [ ] Probar la pestaña Tarifas Proyectadas con más de un rango de pax.

## Cómo validar
Abrir ambos PDF y seguir el punto 06 del interno con un servicio de prueba.

## Datos que pueden quedar viejos
- Configs de TSA: Idconfig 3391 a 3395 — (foto al 2026-12-28)
- Servicio de prueba en TSA: 8517 TEST TRF — (foto al 2026-12-28)
