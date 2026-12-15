# WS Bridge Zona Patagonia: respuesta al cliente (hotel, vendedor, horarios)

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [parte 1](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor.md), [parte 2](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor-parte-2.md)

## Objetivo
Redactar la respuesta al cliente sobre dónde obtener nombre de hotel, vendedor y horarios de pickup/dropoff.

## Estado final
Terminado: texto entregado en el chat. Tel/mail del pasajero quedan fuera (la usuaria sigue revisando).

## Decisiones y por qué
- Hotel: `getItemBooking` → `Table2` → `Info1` (pickup) / `Info2` (dropoff), vinculado por `Item_det_rva` = `ItemId` de getBooking. [código]
- Vendedor: `getBooking` → `Summary/@VendorInfo` (nombre); código en `getItemBooking` → `Table/Cod_vdor` (y `cod_vdor`/`nom_vdor` en getBookingList). `@Agent` = agencia. [datos]
- Horarios: `getItemBooking` → `Table2` → `Horain` / `Horaout`. La usuaria aclara aparte dónde cargarlos en iTRAFFIC (la hora de la Ficha Operativa, `det_rva.hora`, no sale por el WS). [decisión]
- En la respuesta no se menciona que getBookingList vuelve vacío para el usuario WS (queda para soporte). [decisión]

## Archivos, tablas y objetos relevantes
Ver partes 1 y 2.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si cargan la hora sólo en la Ficha Operativa, `Horain`/`Horaout` vendrán vacíos.

## Pendientes
- [ ] Tel/mail del pasajero — usuaria.

## Cómo validar
Llamar getItemBooking con la 145125 y ver `Info1`, `Horain`, `Cod_vdor`.

## Datos que pueden quedar viejos
- Rva 145125: hotel KELTA, vendedor "TEST,VENDEDOR" (cód. 41), ítem 002 Horain "09HS" — (foto al 2026-12-15)
