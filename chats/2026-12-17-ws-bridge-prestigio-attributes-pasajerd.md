# WS Bridge Prestigio (producción): Passengers/Attributes en getBooking

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Prestigio — WebService Bridge de iTRAFFIC (producción `prestigio.itraffic.com.ar/iTraffic_Prestigio.WS/BridgeService.asmx`), como referencia para Zona Patagonia
- **Actualiza a:** [evidencia Attributes/Pasajerd](2026-12-17-ws-bridge-attributes-pasajerd-evidencia.md)

## Objetivo
Probar en un Bridge actualizado si getBooking devuelve los datos adicionales del pasajero.

## Estado final
Parcial: sí devuelve `Attributes`, pero un solo dato por pasajero. Falta comparar con lo cargado en "Otros Datos".

## Decisiones y por qué
- getBooking rva 46564 (usuario WS PATAGONIA, pasado por la usuaria; clave no se guarda): 2 pasajeros (Id 45652 y 45653), cada uno con un `Attributes` `Code`=DNIA, `Description` vacía, `Value` = nro de documento. [datos]
- El usuario `prestigio` del set de pruebas no existe en producción ("Usuario no existente o clave inválida"). [datos]
- Los dos pasajeros traen el mismo valor DNIA y el segundo sin apellido: podría ser dato de la reserva/titular repetido y no del pax. [hipótesis]
- Que `Attributes` salga de `Pasajerd` y que traiga sólo el primer código, sin confirmar. [hipótesis]

## Archivos, tablas y objetos relevantes
- Tabla `Pasajerd` (`Codigodat`, `Descripdat`).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
- Usuario `prestigio` rechazado — era de test — se usó el usuario PATAGONIA que pasó la usuaria.

## Riesgos
- Si el Bridge devuelve un solo dato adicional por pax, mail y teléfono no saldrían juntos.

## Pendientes
- [ ] Ver en iTRAFFIC Prestigio qué "Otros Datos" tienen los pax 45652/45653 de la 46564 (¿sólo DNIA o más?) — usuaria.

## Cómo validar
Cargar EMA2 y TEPA en un pax de Prestigio y repetir getBooking.

## Datos que pueden quedar viejos
- Rva 46564 Prestigio: 2 pax, Attributes DNIA en ambos — (foto al 2026-12-17)
