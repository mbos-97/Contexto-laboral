# WS Bridge Zona Patagonia: nombre del hotel vía búsqueda de hoteles

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [respuesta completa](2026-12-17-ws-bridge-zona-patagonia-respuesta-completa-cliente.md)

## Objetivo
Ver si el nombre del hotel reservado (`HotelBooking/FareId`) se puede cruzar con un método de hoteles en vez de usar `Info1`/`Info2` de getItemBooking.

## Estado final
Parcial: el camino existe en el contrato pero no se pudo probar porque falla en Zona Patagonia.

## Decisiones y por qué
- `Info1`/`Info2` de getItemBooking son el hotel de pickup/dropoff de cada servicio, no el hotel vendido; coincidieron en la 145125 (KELTA) porque el pax se aloja en el hotel reservado. [datos]
- El nombre del hotel vendido sale de: `getHotelFare` (rq = `FareId`) → `HotelFareType/Name`, o `searchHotelFares` (`dateFrom`, `dateTo`, `cityLocation` o `name/@Code`) → `HotelFares` con `@UniqueId` (cruzar con `FareId`), `Name` y `Category/@code`. Que `UniqueId` = `FareId` [hipótesis].
- En Zona Patagonia `searchHotelFares` da SOAP Fault `MissingMethodException: TarifaHotel_ListRow.IsCancellationApplyFromDateNull()` (DLLs de distinta versión) y `getHotelFare` da error genérico: confirma que el Bridge está desactualizado. [datos]

## Archivos, tablas y objetos relevantes
- `schema1.xsd` (`searchHotelFaresRQ1`, `hotelName` con atributo `Code`, `xsstring2` de getHotelFare), `schema2.xsd` (`HotelFareType`: `Name`, `Category`, `HotelAddress`, `HotelPhone`, `UniqueId`).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
- searchHotelFares → MissingMethodException — Bridge desactualizado — pendiente de desarrollo.

## Riesgos
- Hasta actualizar el Bridge, el único dato de hotel que sale es `Info1`/`Info2`.

## Pendientes
- [ ] Desarrollo: actualizar el Bridge de Zona Patagonia; validar getHotelFare(132) y el cruce `UniqueId` = `FareId`.

## Cómo validar
getHotelFare con rq=132 → `Name` = KELTA.

## Datos que pueden quedar viejos
- FareId hotel 132 = KELTA en la 145125 — (foto al 2026-12-17)
