# Comprobante de entrega: ajustes en la encuesta del IT dinámico de Tolkeyen

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Softur — iTRAFFIC / IT dinámico, cliente Tolkeyen
- **Actualiza a:** [2026-11-06-correo-respuesta-tolkeyen-encuesta-pendientes.md](2026-11-06-correo-respuesta-tolkeyen-encuesta-pendientes.md)

## Objetivo
Armar el comprobante de entrega de los ajustes a la encuesta de satisfacción del IT dinámico, sin la parte formal de aviso a administración en la portada.

## Estado final
Terminado: .docx y .pdf de 6 páginas en `Entregables`, con 13 capturas (11 de imgur que pasó la usuaria y 2 tomadas en iTRAFFIC Tolkeyen).

## Decisiones y por qué
- Portada como el comprobante de Eurovips: encabezado "Comprobante de entrega", sin el texto de aceptación (pedido de la usuaria). Además, en la portada van la lista de los 9 ajustes y "A tener en cuenta" (así no queda una página sola con eso). `[decisión]`
- Después, "01 Esquema funcional" con un subtítulo por ajuste (1 a 9), viñetas cortas y capturas con recuadro rojo. Las tres variantes del box de comentarios (puntaje 3, 7 y 10) van recortadas y lado a lado. La captura de la ficha del pasajero se recortó a la fila de Nacionalidad (sin documento ni teléfono). `[decisión]`
- Los textos del box de comentarios según el puntaje no están en Softur.Serenity (están en el front `Travel.Itinerary.Enterprise`). Se describen según las capturas, sin dar los rangos de puntaje. `[datos]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity (`git pull` previo), commits de Tolkeyen sobre la encuesta: `1c84a57ed8` (títulos de encuesta desde textgen), `a4c63e03f0` (Encuesta.nacionalidad desde pasajero.nacion), `c5ebffa868` / `aa7420e09f` (filtro de fecha y reporte "Encuestas con respuestas"), `c92d05eeda` / `77305467e4` (atributo Encuestable en Servicio), `d8db2f26da` y `8c81144fe0` (notificación RENC). `[código]`
- Recordatorio de encuesta: `Parame` `TASK` / `RENC` "RECORDATORIO ENCUESTA", en Receptivo › Notificaciones (`J_receptivo/Notificaciones`). Se carga FechaDesde/FechaHasta = rango de **fecha de salida** (`Reserva.Fec_sal`, no canceladas). `MessageWspCreateReserva.sql`: manda al primer celular de pasajero de la reserva en formato `+<país><número>` (sólo dígitos, 7 a 16), plantilla `Parame` `TWS1` / `RENC` (Content SID `HX…` y `URLVARIABLEXXXX` reemplazado por el link `rva_itxfull`), origen `MOVILFROMWSP`; no repite si la reserva ya tiene mensaje con esa plantilla. `[código]`
- En iTRAFFIC Tolkeyen (producción) el tipo RECORDATORIO ENCUESTA [RENC] ya aparece en Notificaciones (versión v.2026.11.24.12). `[datos]`
- Entregables: `Comprobante de entrega - Ajustes encuesta IT dinamico - Tolkeyen (marca Softur).docx` y `.pdf` (paquete OOXML del comprobante Si, viajo).

## Cambios hechos
- Sólo se generaron los documentos. En iTRAFFIC Tolkeyen se abrió "Nuevo Notificaciones" y se eligió el tipo RENC para la captura, sin guardar. Sin cambios en Softur.Serenity.

## Errores y cómo se resolvieron
- El navegador tenía el login con "Usuario o contraseña inválido"; la usuaria volvió a loguearse.
- La pestaña del navegador escala la captura al tamaño del panel: para que salga nítida, viewport chico (≈1000 px de ancho; teléfono 375×470) y captura en dos partes.
- No hay pdftoppm: las páginas del PDF se revisan renderizando con `Windows.Data.Pdf` (WinRT) desde `powershell.exe` 5.1.

## Riesgos
- El commit `8c81144fe0` (RENC para Tolkeyen) es del mismo 2026-11-30: el envío real depende de tener cargada la plantilla TWS1/RENC aprobada en Twilio y `MOVILFROMWSP`. `[código]`
- Sin el texto de aceptación, el documento no fija el plazo de 7 días para reclamos. `[datos]`

## Pendientes
- [ ] Confirmar que la plantilla de WhatsApp RENC está cargada y probada en Tolkeyen antes de enviar el comprobante — usuaria.
- [ ] Escala de recomendación 1-5 (pedido posterior del cliente): sigue en 0-10 — Softur.

## Cómo validar
1. Abrir el PDF: página 1 portada con 9 ajustes y "A tener en cuenta"; páginas 2 a 6 con los puntos 1 a 9 y figuras 1 a 11.

## Datos que pueden quedar viejos
- Versión de iTRAFFIC Tolkeyen v.2026.11.24.12 — (foto al 2026-11-30)
