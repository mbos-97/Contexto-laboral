# WS Bridge Zona Patagonia: hora de pickup de la Ficha Operativa

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [parte 1](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor.md)

## Objetivo
Confirmar si el WS devuelve la hora de pickup/dropoff que se carga en la Ficha Operativa (rva 145125 / DIP299).

## Estado final
Terminado. No la devuelve.

## Decisiones y por qué
- La Ficha Operativa tiene **una sola columna Hora por ítem** (no hay pickup y dropoff separados); al guardar escribe `det_rva.hora` (`FichaOperativaEndpoint.cs`, `UpdateSomething(... "det_Rva", "hora" ...)`). [código]
- `getBooking` no tiene campo de hora en `ServiceBooking` (sólo `FareId`, `InDate`, `OutDate`). [datos]
- `getItemBooking` trae `Table2` (`det_rvao`) con `Horain`/`Horaout`, que son otros campos: en la 145125 el ítem 002 tiene "09HS" y el resto vacío, mientras que en la ficha están 09:00 (excursión Glaciar Moreno) y 07:15 (traslado del 02/12). La hora de la ficha (`det_rva.hora`) no sale por ningún método probado (`Table1` vino vacía). [datos]
- Para exponerla hay que desarrollarlo en el Bridge (p. ej. agregar la hora al `ServiceBooking`). [hipótesis]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/J_Receptivo/FichaOperativa/FichaOperativaEndpoint.cs` (línea ~80), `FichaOperativaRow.cs` (`Hora`, `TipoHora`), `FichaOperativaRepository.cs` (`UpdateSomething`, `UpdateHotel`, `UpdateVuelo`), `Modules/Common/StoreProcedureKeys.cs` (`iFichaopern_ListItraffic`, `iFichaOperativa_PostUpdate`).
- Tabla `det_rva.hora`; `det_rvao.Horain`/`Horaout`.

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Que algún cliente interprete `Horain`/`Horaout` de `getItemBooking` como la hora de la ficha: no coinciden.

## Pendientes
- [ ] Si Zona Patagonia necesita la hora de pickup por WS, evaluar desarrollo en el Bridge — desarrollo.

## Cómo validar
Cambiar la hora de un ítem en la Ficha Operativa y volver a llamar `getBooking` / `getItemBooking`: el valor no aparece.

## Datos que pueden quedar viejos
- Rva 145125: hora en ficha 09:00 (excursión 01/12) y 07:15 (traslado 02/12); `det_rvao.Horain` ítem 002 = "09HS" — (foto al 2026-12-15)
