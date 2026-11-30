# WS Bridge Caracol: pickup/dropoff, voucher, búsqueda por fecha y tipo de servicio

- **Fecha:** 2026-11-19
- **Proyecto / cliente:** Caracol — WebService Bridge de iTRAFFIC (entorno test)
- **Actualiza a:** No aplica (complementa [set de pruebas Prestigio](2026-11-03-set-pruebas-ws-bridge-prestigio-marca-softur.md))

## Objetivo
Responder 4 consultas técnicas sobre el BridgeService de Caracol test: dónde vienen pickup y dropoff, si hay voucher por servicio, si se buscan reservas por fecha de inicio y cómo se distingue traslado de excursión.

## Estado final
Terminado. Respondido en base al WSDL/XSD publicado y a RQ/RS reales del set de pruebas Prestigio. No se hicieron llamadas en vivo (sin credenciales de Caracol).

## Decisiones y por qué
- **Pickup/dropoff:** sólo están en la tarifa (`ServiceFareType`): `Location` (ciudad de pickup, atributo `code`) y `DropoffLocation`, más `timeFrom`/`timeTo`. En la búsqueda se filtra con `cityLocation` / `cityDropoffLocation`. En la reserva (`getBooking` → `ServiceBooking`) no hay campo de pickup/dropoff: sólo `FareId`, `InDate`, `OutDate`; para obtenerlos hay que llamar `getServiceFare` con el `FareId` (nivel ciudad, no dirección de hotel). Datos de vuelo en `TransportInfo/AirInfo` (vínculo por `ServiceRef`). [código]
- iTRAFFIC guarda hora por ítem (`det_rva.Hora`) y zona de pickup en el maestro de servicios (`Cod_zona`), pero el Bridge no los expone. [código]
- **Voucher:** `getBooking` → `rs/Vouchers` (`VoucherType`: `Id`, `BookingItem` = `ItemId` del servicio, `Description`, `CreationDate`, `File`, `Status`); también lo devuelve `requestVoucher`. `getBookingList` trae una columna `voucher` por reserva en el DataSet `ListSmart`. En la base, `det_rva.voucher` es por ítem. En los ejemplos de test no vinieron vouchers (reservas en RQ, no emitidas). [código] [datos]
- **Fecha de inicio:** sí. `getBookingList` con `dateFrom`/`dateTo` y `dateType` = `S` (salida); `C` creación, `V` vencimiento. También `PullBookingsIdsByModified` con `fechaInFrom`/`fechaInTo` (además de `from`/`to` de modificación, obligatorios). [código]
- **Tipo de servicio:** el nodo indica la familia (`AirBooking`, `HotelBooking`, `ServiceBooking`, `PackageBooking`, `EventBooking`). Traslado y excursión son ambos `ServiceBooking` y la reserva no trae el tipo. El tipo es `Servicio.Tipo` (código de 2 caracteres de la tabla `tip_serv`, configurable por base); en la búsqueda se filtra con `type` (en Prestigio `type=8`). `Category` es el régimen (`REG` = Servicio Regular), no el tipo. [código] [datos]
- Que `FareId` de la reserva sea el `UniqueId` de la tarifa que devuelve `getServiceFare`. [hipótesis]

## Archivos, tablas y objetos relevantes
- Endpoint: `https://test.ringo.softur.com.ar/iTraffic_Caracol.WSBridge/BridgeService.asmx` (WSDL + `?schema=schema1..5`, `?wsdl=wsdl1`).
- XSD: `budget.wsdl` (RQ/RS), `budget.xsd` (`ServiceFareType`, `ServiceBudgetType`), `booking.xsd` (`BookingType`, `ServiceBookingType`, `VoucherType`, `AirSegmentType`).
- Softur.Serenity consultado: `Softur.Serene.Model/Modules/E_Ventas/Entities/Det_rvaRow.generated.cs` (columnas `voucher`, `Hora`, `Cod_tramo`), `Softur.Serene.Model/Modules/A_Maestros/Entities/ServicioRow.generated.cs` (`Tipo` → `tip_serv`, `Cod_zona`). El código del WSBridge no está en Softur.Serenity (sólo `Rate.Engine/AddOns/Iwsbridge`).
- Ejemplos reales: `Entregables/Set de Pruebas WS Bridge Prestigio (marca Softur).docx` (getBookingList, getBooking, searchServiceFares).

## Cambios hechos
Ninguno en sistemas; sólo respuesta en chat.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Los códigos de `tip_serv` de Caracol no se verificaron: dependen de la base.
- El set de pruebas Prestigio expone credenciales reales; no copiarlas a otros documentos.

## Pendientes
- [ ] Confirmar con la base de Caracol la lista de códigos de `tip_serv` (traslado, excursión, etc.) — soporte/desarrollo.
- [ ] Si el cliente necesita pickup por hotel/hora o tipo de servicio dentro de `getBooking`, evaluar desarrollo en el Bridge — desarrollo.

## Cómo validar
Abrir el WSDL y los `schema1..5` del endpoint; hacer `getBooking` y `getServiceFare` con una reserva de Caracol test y ver `FareId` → `Location`/`DropoffLocation`.

## Datos que pueden quedar viejos
- Métodos publicados en el Bridge Caracol test: 47 (incluye `PullBookingsIdsByModified`, `requestVoucher`, `getItemBooking`) — (foto al 2026-11-19)
