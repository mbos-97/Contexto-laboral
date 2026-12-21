# Instructivo itinerario Latitud: segmentado por bloques + traducciones

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Latitud Ushuaia (código 05071)
- **Actualiza a:** [2026-12-17-instructivo-itinerario-latitud-texto-fijo-paquetes-restricciones.md](2026-12-17-instructivo-itinerario-latitud-texto-fijo-paquetes-restricciones.md)

## Objetivo
El usuario pidió segmentar: una captura parcial del itinerario con sólo sus números, explicar de dónde sale cada uno y recién después pasar a la captura siguiente (para no volver a la página 1). Más una página final de traducciones.

## Estado final
Terminado. `Trabajo/Entregables/Instructivo itinerario Latitud.docx` y `.pdf` (11 páginas, 27 figuras), sobrescritos.

## Decisiones y por qué
- Estructura: 01 itinerario (portada del usuario intacta) + marcas; 02 Encabezado (captura + texto fijo + datos 1-2); 03 Servicios del día (captura del 15/03 + datos 3,4,5,7,8,10,11; captura del 16/03 + dato 6; vuelo 9 de otra reserva); 04 Cierre (todo texto fijo); 05 Servicios que no se muestran; 06 Restricciones; 07 Traducciones. [decisión]
- Se sacaron las mini-capturas del itinerario por dato: la captura del bloque queda justo arriba. [decisión]
- En traducciones se marcan A, B, C (letras) para no confundir con los números 1-11. [decisión]

## Traducciones (verificado)
- Idioma del itinerario = Reserva › Más Datos › Idioma (`reserva.Oricont` → `@idiomait` en `iDet_rvait_SelectBooking`). [código]
- Observaciones: `Textgenxidioma` del idioma de la reserva y, si no hay, valor base (Idioma vacío). [código]
- Según el usuario: disponible en español, inglés y francés; Titulo IT y observaciones se cargan por idioma en Maestros › Servicios › Textgen (selector Idioma). [datos]
- La reserva de prueba está en PORTUGUES; el servicio 261 tiene en ESPAÑOL "TRASLADO DESDE EL AEROPUERTO HACIA SU HOTEL" / "PRUEBA NUEVA 1232312313". [datos]

## Archivos (Softur.Serenity)
- `.../ScriptsBD/Sp/iDet_rvait_SelectBooking.sql`: `@idiomait` (líneas ~437-441), bloque `OBSERVACIONESITXITEM_05071` (~4455), bloque `IT_TEXTGEN_76_74_00313` (sólo IT03, no aplica a Latitud).
- No se guardó nada en el iTRAFFIC del cliente (sólo se abrieron pantallas).

## Agregado: maqueta de restricciones en el itinerario
- Las restricciones alimentarias (Textgen RESERVA 86) hoy no salen en el itinerario; el usuario lo va a pedir a desarrollo. [decisión]
- Maqueta: `Entregables/Maqueta itinerario Latitud - restricciones alimentarias.png`. Itinerario real de la OE6798 (HTML bajado, render headless) con un renglón "Restricciones alimentarias: test restriccion" al final del detalle de servicios, antes del cierre, recuadrado en naranja. [datos]
