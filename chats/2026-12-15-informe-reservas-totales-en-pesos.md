# Informe de Reservas: totales en pesos

**Fecha:** 2026-12-15

## Pregunta
En el listado de Reservas, ¿qué moneda hay que elegir para que el informe muestre todos los totales en $?

## Respuesta `[código]`
- **Moneda Listado** (campo `MonedaSaldo`) = **Pesos** (código `P`). Es la moneda a la que se convierten los importes.
- **Moneda Filtro** (campo `MonedaRva`) se deja vacía. Si se completa, sólo aparecen las reservas en esa moneda.
- Si Moneda Listado queda vacía, el informe usa la Moneda Filtro y, si esa también está vacía, Dólares (`D`).
- Tipo de cambio: primero el de la primera factura de la reserva (`Comprobcambio` FAC). Si no hay, la última cotización de `Monecoti` con fecha menor o igual a la fecha de la reserva.

## Fuentes (Softur.Serenity)
- `Softur.Serene.Web/Modules/Z_Reportes/Reserva_List/Reserva_ListColumns.cs` y `Reserva_ListGrid.ts`
- `Modules/Common/StoreProcedureKeys.cs` (ReservaList = `iLRESERVA_ListItraffic`)
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iLRESERVA_ListItraffic.sql`
