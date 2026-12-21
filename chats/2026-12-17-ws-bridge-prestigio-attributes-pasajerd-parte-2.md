# WS Bridge: Attributes devuelve un solo dato adicional por pasajero

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Prestigio (referencia) / Zona Patagonia — WebService Bridge de iTRAFFIC
- **Actualiza a:** [Prestigio Attributes](2026-12-17-ws-bridge-prestigio-attributes-pasajerd.md)

## Objetivo
Comparar lo que devuelve getBooking (rva 46564 Prestigio) con los "Otros Datos" cargados en el pasajero.

## Estado final
Terminado: confirmado que el Bridge devuelve un solo dato adicional por pasajero.

## Decisiones y por qué
- El pax tiene 5 datos en "Otros Datos" (`Pasajerd`): TEPA (Id 1504), EMAI (1505), DISP (1506), LANG (1507), DNIA (1508). getBooking devuelve sólo DNIA, el último cargado (Id más alto). [datos]
- Conclusión: `Attributes` sí sale de `Pasajerd`, pero el Bridge devuelve **uno solo** (el último). Con la versión actual, mail y teléfono no salen juntos ni salen si hay otro dato cargado después. Requiere desarrollo en el Bridge para devolver todos. [datos] [hipótesis: "el último" por orden de Id]
- `Description` vuelve vacía aunque en iTRAFFIC se ve la descripción del código. [datos]

## Archivos, tablas y objetos relevantes
- Tabla `Pasajerd` (`Idpasajerd`, `Idpasajero`, `Codigodat`, `Descripdat`).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Informar al cliente que el mail/teléfono salen por Attributes sería incorrecto con el Bridge actual.

## Pendientes
- [ ] Desarrollo: que getBooking devuelva todos los `Pasajerd` del pax en `Attributes` (y la descripción), y actualizar el Bridge de Zona Patagonia.

## Cómo validar
getBooking 46564 en Prestigio → debería traer 5 `Attributes` por el pax 45652.

## Datos que pueden quedar viejos
- Pax 45652 rva 46564: 5 datos adicionales, WS devuelve 1 (DNIA) — (foto al 2026-12-17)
