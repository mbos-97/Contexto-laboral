# WS Bridge Zona Patagonia: teléfono/mail del titular, hotel incorporado y vendedor

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** Zona Patagonia — WebService Bridge de iTRAFFIC (producción: `zonapatagonia.itraffic.com.ar/WSBridge/BridgeService.asmx`)
- **Actualiza a:** Complementa [WS Bridge Caracol](2026-11-19-ws-bridge-caracol-pickup-voucher-fechas-tipos.md)

## Objetivo
Ver si `getBooking` / `getBookingList` devuelven: 1) celular del pax titular, 2) mail del titular, 3) hotel incorporado en la reserva, 4) cómo identificar al vendedor. Reserva de prueba 145125.

## Estado final
Terminado. Llamadas en vivo a `getBooking`, `getBookingList`, `getItemBooking` y `getHotelFare` con el usuario WS que pasó la usuaria (no se guarda la clave).

## Decisiones y por qué
- **Celular y mail del titular: no vienen.** `Passengers` (`BookingPassengerType`) no tiene campos de teléfono ni mail (sólo nombre, documento, dirección, nacionalidad, sexo, fechas y `Attributes` código/valor, que vino vacío). En la base sí existen: tabla de pasajeros `Cel_Tel` (CEL Personal), `Fijo_Tel`, `Lab_Tel`, `Pers_Mail`. Exponerlos requiere desarrollo en el Bridge (p. ej. por `Attributes`). [código] [datos]
- **Hotel incorporado:** en `getBooking` el hotel viene sólo como `HotelBooking` con `FareId` (132), sin nombre; `getHotelFare` con ese FareId devolvió error genérico. Los servicios traen `MustLinkToHotel=true` pero no el hotel. El nombre sí viene en **`getItemBooking`** (`bookingid` = nro de reserva): `Table2` (= `det_rvao`) trae `Info1`/`Info2` por ítem = hotel de pickup/dropoff ("KELTA" en la 145125). En los SP de Serenity `det_rvao.info1 as hotel`. [código] [datos]
- **Vendedor:** `getBooking` → `Summary/@VendorInfo` trae el nombre del vendedor ("TEST,VENDEDOR"); `@Agent` es la agencia cliente (144), no el vendedor. `getItemBooking` → `Table/Cod_vdor` = 41 (código). `getBookingList` tiene columnas `cod_vdor` y `nom_vdor`. No hay método de maestro de vendedores en el Bridge: mapear por nombre/código con la tabla interna o usar `nom_vdor`. Que `VendorInfo` sea el nombre del `Cod_vdor` 41 [hipótesis] (código del Bridge no está en Serenity).
- **getBookingList devolvió 0 filas** con cualquier filtro (por fecha de creación, salida y con rq=145125): lista sólo reservas asociadas al usuario/agencia del WS; el usuario WSZONA no tendría reservas asociadas. [datos]

## Archivos, tablas y objetos relevantes
- Métodos: `getBookingRQ` (`pos/id`,`pos/clave`,`rq`=nro rva), `getBookingListRQ` (+`dateFrom`,`dateTo`,`dateType` C/S/V), `GetItemBookingRQ` (`bookingid`), `getHotelFare` (elemento `xsstring2`: `currency`,`budgetid`,`bookingid` formato `99999999999-999`,`rq`).
- Softur.Serenity: `Softur.Serene.Model/Modules/E_Ventas/Entities/PasajeroRow.generated.cs` (`Cel_Tel`, `Pers_Mail`), `.../E_Ventas/Entities/Det_rvaoRow.generated.cs` (`Info1`, `Info2`), `Migrations/DefaultDB/DefaultDB_2017*_sp*.cs` (`det_rvao.info1 as hotel`), `.../A_Maestros/Entities/VendedorRow.generated.cs`.

## Cambios hechos
Ninguno; sólo consultas de lectura y respuesta en chat.

## Errores y cómo se resolvieron
- `getHotelFare` → "Ha ocurrido un error en la Aplicación" (con y sin `bookingid`) — no resuelto; se usó `getItemBooking`.

## Riesgos
- Es base de producción del cliente: sólo métodos de consulta.
- `getItemBooking` devuelve JSON crudo de tablas (`det_rva`/`det_rvao`): estructura poco formal, puede cambiar.

## Pendientes
- [ ] Si el cliente necesita celular/mail del titular en el WS, evaluar desarrollo en el Bridge — desarrollo.
- [ ] Revisar por qué `getBookingList` no devuelve reservas para WSZONA (agencia asociada al usuario WS) — soporte.

## Cómo validar
Llamar `getBooking` y `getItemBooking` con la 145125 y ver `Summary/@VendorInfo`, `Cod_vdor` y `Table2/Info1`.

## Datos que pueden quedar viejos
- Rva 145125: DIP299, agencia 144, vendedor cod 41 "TEST,VENDEDOR", hotel KELTA, FareId hotel 132 — (foto al 2026-12-15)
