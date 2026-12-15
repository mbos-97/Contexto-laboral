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

## Corrección del usuario (misma fecha)
- Según el usuario, en la práctica es **al revés**: para tener los totales en $ va **Pesos en "Moneda Filtro"**.
- El código de la grilla dice otra cosa (`MonedaRva` filtra por la moneda de la reserva y `MonedaSaldo` convierte), así que la diferencia estaría en uno de estos dos lugares:
  - las etiquetas, que salen de la tabla de traducciones (`DisplayNameFromTraduction`) y pueden estar invertidas en la base del cliente;
  - el "Informe Reservas" impreso, que recibe `monedarva`/`monedasaldo` por XML y se arma fuera de Softur.Serenity.
- **Regla:** dar como válido lo que vio el usuario en pantalla. Antes de responder sobre estos dos campos, confirmar con una prueba.
