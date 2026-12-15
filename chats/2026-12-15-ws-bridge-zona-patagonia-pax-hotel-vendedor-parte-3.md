# WS Bridge Zona Patagonia: teléfono y mail del pasajero en todos los métodos

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [parte 1](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor.md)

## Objetivo
Revisar si algún método del Bridge (no sólo getBooking/getBookingList) devuelve teléfono o mail del pasajero.

## Estado final
Terminado. Ningún método tipado los devuelve.

## Decisiones y por qué
- Se buscaron campos phone/tel/mail/cel/contact en los 5 esquemas del Bridge: el único teléfono es `HotelPhone` (de la tarifa de hotel). El tipo de pasajero (`BookingPassengerType`, usado en getBooking, makeBooking, getBudget, add/modBookingPassenger) no tiene teléfono ni mail; sólo `Attributes` (código/valor), que en la 145125 vino vacío. [código] [datos]
- `getItemBooking` trae `det_rva`/`det_rvao`, no la tabla de pasajeros. [datos]
- Sólo se podrían sacar con los métodos genéricos `dataAccess` (`scriptRequest`) o `getStoreProcedureCustom` (`sp` + `parameters`), que ejecutan consultas/SP sobre la base. No se probaron: es la base de producción del cliente y son datos personales; se pidió OK a la usuaria. [decisión]

## Archivos, tablas y objetos relevantes
- Esquemas `?schema=schema1..5` del Bridge Zona Patagonia; tabla de pasajeros `Cel_Tel`, `Pers_Mail` (`PasajeroRow.generated.cs`).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Usar `dataAccess`/`getStoreProcedureCustom` en una integración es frágil (depende de SQL/SP propios) y expone la base.

## Pendientes
- [ ] Definir si se prueba `getStoreProcedureCustom`/`dataAccess` o si se cotiza agregar tel/mail al `Passengers` del getBooking — usuaria / desarrollo.

## Cómo validar
Revisar los esquemas del Bridge buscando `Phone`/`Mail`.

## Datos que pueden quedar viejos
- Métodos del Bridge Zona Patagonia: 43 — (foto al 2026-12-15)
