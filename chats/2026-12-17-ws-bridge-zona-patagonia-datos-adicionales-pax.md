# WS Bridge Zona Patagonia: datos adicionales del pasajero (mail/teléfono) en getBooking

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [parte 3](2026-12-15-ws-bridge-zona-patagonia-pax-hotel-vendedor-parte-3.md)

## Objetivo
Verificar lo que dicen los desarrolladores: si en la ficha del pasajero se cargan "Otros Datos" (EMA2 = E-mail Particular, TEPA = Teléfono Particular), el WS los devuelve.

## Estado final
Parcial. La usuaria cargó los datos en un pasajero de la rva 145125; al 2026-12-17 getBooking sigue devolviendo `Passengers/Attributes` vacío y ni getBooking ni getItemBooking traen esos valores. Se pidió confirmar en qué pasajero se cargó y si se grabó.

## Decisiones y por qué
- "Otros Datos" del pasajero se guarda en la tabla `Pasajerd` (`Idpasajero`, `Codigodat`, `Descripdat`). Es el candidato natural para `Passengers/Attributes` (`Code`, `Description`, `Value`). [código] [hipótesis]
- getBooking devuelve un solo pasajero (Id 169898, VAN DER VEEN) aunque la reserva tiene 2 ADT + 1 CHD. Si el dato se cargó en otro pasajero, no aparece. [datos]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/E_Ventas/Pasajero/PasajeroForm.generated.cs` (categoría "Otros Datos" → `PasajerdEditor`), `Softur.Serene.Model/Modules/E_Ventas/Entities/PasajerdRow.generated.cs` (tabla `Pasajerd`).

## Cambios hechos
Ninguno; sólo consultas.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si el Bridge sólo devuelve un pasajero, el mail/teléfono de los demás no saldría.

## Pendientes
- [ ] Confirmar pasajero (Id) donde se cargaron EMA2/TEPA y que la ficha quedó grabada; volver a probar — usuaria.

## Cómo validar
getBooking de la 145125 → `Passengers/Attributes` con `Code` EMA2/TEPA.

## Datos que pueden quedar viejos
- getBooking 145125: 1 pasajero devuelto (Id 169898), Attributes vacío — (foto al 2026-12-17)
