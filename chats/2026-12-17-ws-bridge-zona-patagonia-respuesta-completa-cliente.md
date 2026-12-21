# WS Bridge Zona Patagonia: respuesta completa al cliente

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [respuesta parcial](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor-parte-4.md), [datos adicionales pax](2026-12-17-ws-bridge-zona-patagonia-datos-adicionales-pax-parte-3.md)

## Objetivo
Respuesta al cliente con los 4 datos: hotel, vendedor, horarios pickup/dropoff y mail/teléfono del pasajero.

## Estado final
Terminado: texto entregado en el chat.

## Decisiones y por qué
- Mail/teléfono: se informan en getBooking → `Passengers/Attributes` (`Code`/`Description`/`Value`), cargados en el pasajero en "Otros Datos" (tabla `Pasajerd`; códigos EMA2 = E-mail Particular, TEPA = Teléfono Particular). Según desarrollo es así; en Zona Patagonia no se vio funcionar porque el Bridge estaría desactualizado (supuesto de la usuaria). [decisión] [hipótesis]
- Hotel, vendedor y horarios: igual que la [parte 4](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor-parte-4.md). [código]
- No se menciona al cliente que su WS está desactualizado ni el tema getBookingList vacío. [decisión]

## Archivos, tablas y objetos relevantes
Ver memorias enlazadas.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si el cliente prueba antes de actualizar el Bridge, `Attributes` vendrá vacío.

## Pendientes
- [ ] Actualizar el Bridge de Zona Patagonia y validar `Attributes` con la 145125 — desarrollo.

## Cómo validar
getBooking 145125 → `Passengers/Attributes` con EMA2 y TEPA.

## Datos que pueden quedar viejos
- Códigos de dato adicional EMA2/TEPA en la base de Zona Patagonia — (foto al 2026-12-17)
