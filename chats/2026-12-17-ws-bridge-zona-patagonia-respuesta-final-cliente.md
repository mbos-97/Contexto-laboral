# WS Bridge Zona Patagonia: respuesta final al cliente

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [respuesta v2](2026-12-17-ws-bridge-zona-patagonia-respuesta-completa-cliente-parte-2.md), [Attributes un solo dato](2026-12-17-ws-bridge-prestigio-attributes-pasajerd-parte-2.md)

## Objetivo
Cerrar la respuesta al cliente con los 4 puntos.

## Estado final
Terminado: texto final entregado en el chat.

## Decisiones y por qué
- Punto 1: se informa que mail y teléfono vienen en getBooking → `Passengers/Attributes`, cargados como datos adicionales del pasajero ("Otros Datos"). Decisión de la usuaria: lo que quería validar era que `Attributes` trae los datos adicionales, y eso se confirmó en Prestigio. [decisión]
- La limitación de "un solo dato por pasajero" no va en el texto al cliente; queda registrada para desarrollo. [decisión]
- Resto de los puntos igual que la v2. [decisión]

## Archivos, tablas y objetos relevantes
Ver memorias enlazadas.

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con el Bridge actual sólo sale el último dato adicional por pasajero; en Zona Patagonia `Attributes` viene vacío hasta actualizar.

## Pendientes
- [ ] Actualizar el Bridge de Zona Patagonia — desarrollo.

## Cómo validar
Con el Bridge actualizado: getBooking 145125 → `Attributes`; getHotelFare 132 → KELTA.

## Datos que pueden quedar viejos
No aplica.
