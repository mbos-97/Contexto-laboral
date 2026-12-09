# Tarifa proyectada en servicios y hoteles (Serenity)

- **Fecha:** 2026-12-09
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general, sin cliente puntual)
- **Actualiza a:** No aplica

## Objetivo
Entender cómo funciona la "tarifa proyectada" ligada a la tarifa original en tarifas de servicios (cost_ser) y hoteles (costohtl): casos, comportamiento, configuración y SPs necesarios.

## Estado final
Terminado (análisis de código). No probado en una base real.

## Decisiones y por qué
- En el código hay **cuatro piezas distintas** con el nombre "proyectada" y no dependen entre sí. [código]
  1. **Vigencias** (pestaña "Tarifas Proyectadas" en servicios / "Vigencias" en hoteles): al guardar la tarifa, por cada vigencia se crea una copia de la original con esas fechas. Servicios: config `TARIFASPROYECTADAS=.T.` → SP `Sp_TarifasProyectadas`; la copia queda con prioridad fija `TP`, `idcost_serori` = id original, `AbrevExterno` = id de la vigencia y Observ "Tarifa Original N//...". Hoteles: config `GENERARVIGENCIAS=.T.` → SP `Sp_GenerarVigencias`; mantiene la prioridad original, `Idcostohtlori` = original, `idcostohtl_vigenciaorigen` = vigencia, copia los textos. [código]
  2. **Botón "Proyectar Tarifa"** en la grilla de tarifas de servicios: config `PROYECTARBUTTON`; pide fechas, prioridad nueva y % incremento → SP `iProyectar_Tarifas`. Sólo servicios. [código]
  3. **Búsqueda en la reserva** (`iCost_Ser_GetDetRva` / `iCostoHtl_GetDetRva`): con configs `PRIORIDADPROYECTADA` y `PRIORIDADNETA` (valor = código de prioridad de 2 letras), si no hay tarifa en la prioridad pedida con vigencia de servicio y de venta, usa la prioridad proyectada; si la pedida es la proyectada, primero busca la neta. Si tampoco hay, marca falta de tarifa. [código]
  4. **Indicador en el buscador de tarifas de la reserva**: config `IT_INFORMATIVOPR` muestra el campo `InfoPrio` ("Informativo Prioridad") de la tarifa, descrito con el parámetro `IFPR` (alta por migración: 'NA' = "FALTA PROYECCION"). [código]
- SPs `iCost_ser_CreatefromotherFare` / `iCostoHtl_CreatefromotherFare` (clonan la tarifa neta o proyectada de 1 a 3 años atrás, a prioridad `PRIORIDADPROYECTADA` con % de la tabla `utilidad`) **no los llama ninguna pantalla ni SP** del repo: uso manual. [código]

## Archivos, tablas y objetos relevantes
- Repo Softur.Serenity, `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/`: `Itraffic_ValidEnt.sql` (líneas ~2264 servicios y ~6345 hoteles), `Sp_TarifasProyectadas.sql`, `Sp_GenerarVigencias.sql`, `iProyectar_Tarifas.sql`, `iCost_Ser_GetDetRva.sql`, `iCostoHtl_GetDetRva.sql`, `iCost_ser_CreatefromotherFare.sql`, `iCostoHtl_CreatefromotherFare.sql`, `iTarifaServ_ListSmart.sql`, `iTarifaHotel_ListSmart.sql`.
- Web: `Modules/B_Tarifas/Cost_ser/` (Cost_serGrid.ts, Cost_serForm.generated.cs, ProyectarTarifas/*), `Modules/B_Tarifas/Costser_vigencias/`, `Modules/B_Tarifas/Costohtl_vigencias/`, `Modules/E_Ventas/Det_rva/TarifaServLazyEditor.ts` y `TarifaHotelLazyEditor.ts`.
- Tablas: `cost_ser`, `costser_vigencias`, `costohtl`, `costohtl_vigencias`, `config`, `parame` (TPRI, IFPR), `utilidad`.

## Cambios hechos
No aplica (sólo lectura).

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Servicios: al volver a guardar la original, las copias por vigencia **sólo actualizan fechas, no precios**; en hoteles sí copian precios/costos. [código]
- El campo "Proyección estimada %" de la vigencia de servicios se guarda pero **ningún SP lo aplica**. [código]
- `Sp_TarifasProyectadas` fuerza prioridad `TP`: tiene que existir en el parámetro TPRI y, para que la reserva la tome como respaldo, `PRIORIDADPROYECTADA` debería ser `TP`. [hipótesis]
- `iProyectar_Tarifas`: el % incremento llega al SP pero **no se aplica** (copia precios igual), y copia `Fileid`, `idcost_serori` e `InfoPrio` de la original (no la vincula como origen). Toma todas las tarifas visibles en la grilla (filtros), no sólo las seleccionadas. [código]
- `iProyectar_Tarifas` usa `OPENJSON`/`STRING_ESCAPE`: requiere SQL Server 2016+ con compatibilidad 130. [código]

## Pendientes
- [ ] Si se vende/usa: confirmar con desarrollo lo del % no aplicado y las copias que no actualizan precios — usuaria.

## Cómo validar
Base de prueba: activar config, cargar vigencia en una tarifa, guardar y ver que aparezcan las copias (prioridad TP / Observ "Tarifa Original"). Cotizar un servicio en fechas sin tarifa neta y ver que tome la proyectada.

## Datos que pueden quedar viejos
- Último commit del repo consultado — 7d223bc028 del 2026-12-07 — (foto al 2026-12-09)
