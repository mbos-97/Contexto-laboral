# WS Bridge Zona Patagonia: respuesta completa al cliente v2 (nombre de hotel corregido)

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [respuesta completa v1](2026-12-17-ws-bridge-zona-patagonia-respuesta-completa-cliente.md), [nombre de hotel](2026-12-17-ws-bridge-zona-patagonia-nombre-hotel-busqueda.md)

## Objetivo
Rearmar la respuesta al cliente con el punto 2 corregido.

## Estado final
Terminado: texto entregado en el chat. Reemplaza a la v1.

## Decisiones y por qué
- Punto 2 (hotel): el hotel vendido se identifica por `HotelBooking/FareId` y su nombre se obtiene con getHotelFare (rq = FareId) o searchHotelFares (`UniqueId` = FareId); `Info1`/`Info2` de getItemBooking quedan como hotel de pickup/dropoff. Motivo: `Info1`/`Info2` no son el hotel vendido. [decisión]
- Puntos 1, 3 y 4 sin cambios respecto de la v1. [decisión]

## Archivos, tablas y objetos relevantes
Ver memorias enlazadas.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- En Zona Patagonia getHotelFare/searchHotelFares y `Attributes` no funcionan hasta actualizar el Bridge.

## Pendientes
- [ ] Actualizar el Bridge de Zona Patagonia y validar puntos 1 y 2 — desarrollo.

## Cómo validar
Con el Bridge actualizado: getBooking 145125 (`Attributes`), getHotelFare 132 (`Name` = KELTA).

## Datos que pueden quedar viejos
No aplica.
