# WS Bridge Zona Patagonia: datos adicionales del pax siguen sin salir

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [datos adicionales del pax](2026-12-17-ws-bridge-zona-patagonia-datos-adicionales-pax.md)

## Objetivo
Reintentar getBooking después de que la usuaria confirmó que la reserva 145125 quedó grabada con EMA2/TEPA en `Pasajerd`.

## Estado final
Bloqueado en desarrollo. getBooking devuelve exactamente la misma respuesta que antes de cargar los datos: `Passengers/Attributes` vacío, un solo pasajero (Id 169898).

## Decisiones y por qué
- Con el dato grabado en `Pasajerd` y la respuesta idéntica, el Bridge (al menos en la versión instalada en Zona Patagonia) no está llenando `Attributes` desde `Pasajerd`, o lo lee de otro pasajero/condición. Se deriva a desarrollo con la evidencia. [datos]
- El código del Bridge no está en Softur.Serenity; en Serenity `Pasajerd` sólo aparece en SPs de pasajero (`iPasajerd_CreateUpdate`, `iPasajerd_xPax`, `iPasajerd_EquivalenciasUpdate`). [código]

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Model/Migrations/DefaultDB/DefaultDB_20210617_193300_AjusteSP.cs`, `DefaultDB_20240523_104700_AjusteSP.cs`, `DefaultDB_20240911_125600_AjusteSP.cs`.

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Sin el ajuste del Bridge, el cliente no obtiene mail/teléfono del pax.

## Pendientes
- [ ] Desarrollo: revisar por qué getBooking no devuelve `Pasajerd` en `Attributes` (rva 145125, pax 169898, códigos EMA2/TEPA) y si hace falta actualizar el Bridge de Zona Patagonia.

## Cómo validar
getBooking 145125 → `Passengers/Attributes` con `Code` EMA2 y TEPA.

## Datos que pueden quedar viejos
- getBooking 145125 sin cambios respecto de la consulta anterior — (foto al 2026-12-17)
