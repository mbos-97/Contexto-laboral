# Tarifa proyectada: % de incremento sin aplicar y SP del botón sin migración

- **Fecha:** 2026-12-09
- **Proyecto / cliente:** Softur / iTRAFFIC (activación de configs en un cliente)
- **Actualiza a:** [2026-12-09-tarifa-proyectada-servicios-y-hoteles.md](2026-12-09-tarifa-proyectada-servicios-y-hoteles.md)

## Objetivo
Explicar por qué el % de incremento no se aplica y validar la carga de la config `PRIORIDADPROYECTADA`.

## Estado final
Terminado (análisis de código).

## Decisiones y por qué
- `iProyectar_Tarifas` recibe `@markup` (declarado `DECIMAL` sin escala, o sea sin decimales) pero no lo usa en ninguna línea: copia los precios iguales. [código]
- `Sp_TarifasProyectadas` sólo agrega la columna `ProyeccionPorcentaje` y no la lee. [código]
- `iProyectar_Tarifas.sql` **no lo ejecuta ninguna migración** (sólo figura en el csproj): no se instala solo con la versión; hay que crearlo a mano en la base. Al final guarda el historial con otro nombre de SP (`iFichaopern_ListItraffic`), copiado de otro script. Último cambio del archivo: 2023-03-10. [código]
- La lógica para aplicar % sí existe en `iCost_ser_CreatefromotherFare` / `iCostoHtl_CreatefromotherFare` (porcentaje de la tabla `utilidad`, redondeo y recálculo de IVA y totales): sirve como modelo para el arreglo. [código]
- Config `PRIORIDADPROYECTADA`: Idterminal TODAS y valor `TP` es correcto; los SP no filtran por terminal y toman los 2 primeros caracteres. [código]

## Archivos, tablas y objetos relevantes
Repo Softur.Serenity: `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iProyectar_Tarifas.sql`, `Sp_TarifasProyectadas.sql`, `iCost_ser_CreatefromotherFare.sql`; `Softur.Serene.Model/Migrations/DefaultDB/*.cs` (no hay migración de iProyectar_Tarifas); tabla `config`.

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
- En la memoria anterior se dijo que todos los SP vienen con la versión — `iProyectar_Tarifas` no tiene migración — corregido acá.

## Riesgos
- Si se activa `PROYECTARBUTTON` y el SP no existe en la base, el botón da error.

## Pendientes
- [ ] Pedir a desarrollo: aplicar el % en `iProyectar_Tarifas` y en las vigencias de servicios (`ProyeccionPorcentaje`), con recálculo de IVA/totales, y agregar la migración del SP — usuaria.

## Cómo validar
Proyectar una tarifa con 10% en una base de prueba y comparar los precios de la copia con los de la original.

## Datos que pueden quedar viejos
- Último cambio de iProyectar_Tarifas.sql — e829cc30a2 del 2023-03-10 — (foto al 2026-12-09)
