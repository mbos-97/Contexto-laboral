# WS Bridge: ¿getBooking trae Pasajerd en Passengers/Attributes?

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [respuesta completa v2](2026-12-17-ws-bridge-zona-patagonia-respuesta-completa-cliente-parte-2.md)

## Objetivo
Verificar si es cierto que getBooking devuelve los datos adicionales del pasajero (`Pasajerd`).

## Estado final
Indicio a favor, sin confirmar en Zona Patagonia.

## Decisiones y por qué
- En el set de pruebas Prestigio (base PATAGONIA, getBooking rva 46889) `Passengers/Attributes` vino con `Code` = DNIA y `Value` = un número: es un dato adicional cargado en el pasajero, con la misma forma que `Pasajerd` (código / descripción / valor). Indica que el Bridge sí llena `Attributes` desde `Pasajerd` en otras instalaciones. [datos] [hipótesis]
- En ese ejemplo vino un solo `Attributes`: falta confirmar si el Bridge devuelve todos los datos adicionales del pax o sólo uno. [hipótesis]
- En Zona Patagonia sigue vacío (Bridge desactualizado). Código del Bridge no disponible. [datos]

## Archivos, tablas y objetos relevantes
- `Entregables/Set de Pruebas WS Bridge Prestigio (marca Softur).docx` (RS getBooking 46889).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si sólo devuelve un dato adicional, mail y teléfono no saldrían juntos.

## Pendientes
- [ ] Desarrollo: confirmar que `Attributes` sale de `Pasajerd` y que devuelve todos los códigos (EMA2 y TEPA).

## Cómo validar
Con el Bridge de Zona actualizado: getBooking 145125 → dos `Attributes` (EMA2, TEPA).

## Datos que pueden quedar viejos
- Rva 46889 base PATAGONIA: Attributes DNIA — (foto al 2026-11-03, set de pruebas)
