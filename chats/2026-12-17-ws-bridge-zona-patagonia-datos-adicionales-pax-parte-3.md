# WS Bridge Zona Patagonia: tercer chequeo de datos adicionales del pax

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [parte 2](2026-12-17-ws-bridge-zona-patagonia-datos-adicionales-pax-parte-2.md)

## Objetivo
Reconsultar la rva 145125 después de que la usuaria grabó más información.

## Estado final
Sin cambios: getBooking idéntico byte a byte; en getItemBooking sólo cambió `Timestamp_column` de la reserva (confirma que se grabó). Sigue derivado a desarrollo.

## Decisiones y por qué
- El cambio de timestamp prueba que la grabación llegó a la base, pero el Bridge no expone esos datos en ningún método consultado. [datos]

## Archivos, tablas y objetos relevantes
Ver parte 2.

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
No aplica.

## Pendientes
- [ ] Desarrollo: revisar por qué getBooking no llena `Passengers/Attributes` desde `Pasajerd`.

## Cómo validar
getBooking 145125 → `Passengers/Attributes`.

## Datos que pueden quedar viejos
- Timestamp rva 145125 cambió de AAAAABMc9Ko= a AAAAABMc9vg= — (foto al 2026-12-17)
