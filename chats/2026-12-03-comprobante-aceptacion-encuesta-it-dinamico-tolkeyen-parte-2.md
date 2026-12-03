# Comprobante de aceptación encuesta Tolkeyen: sin descripción y punto 9 corregido

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Softur — iTRAFFIC / IT dinámico, cliente Tolkeyen
- **Actualiza a:** [2026-12-03-comprobante-aceptacion-encuesta-it-dinamico-tolkeyen.md](2026-12-03-comprobante-aceptacion-encuesta-it-dinamico-tolkeyen.md)

## Objetivo
Sacar la descripción "Mejoras en la encuesta..." y corregir el punto 9 del detalle.

## Estado final
Terminado: hoja de aceptación (1 página) y detalle (6 páginas), en Word y PDF. No se enviaron al cliente.

## Decisiones y por qué
- Sin la bajada "Mejoras en la encuesta...": fueron desarrollos, no mejoras. Se sacó de los dos documentos. `[decisión]`
- Punto 9 del detalle: "rango de fechas de fin del viaje", según `Reserva.Fec_fin`. `[código]`

## Archivos, tablas y objetos relevantes
- Entregables: `Comprobante de aceptacion - Ajustes encuesta IT dinamico - Tolkeyen (marca Softur)` (.docx y .pdf), `Comprobante de entrega - Ajustes encuesta IT dinamico - Tolkeyen (marca Softur).docx` y `Comprobante de entrega - Ajustes encuesta IT dinamico - Tolkeyen.pdf` (para Dropbox).
- Softur.Serenity: sin consultas nuevas.

## Cambios hechos
- Se editaron los dos documentos y se exportaron a PDF.

## Errores y cómo se resolvieron
- En Git Bash, `"$W\$A"` no separa carpeta y archivo (escapa la variable): los archivos salieron con otro nombre y se movieron a Entregables.

## Riesgos
- Hasta reemplazar el PDF en Dropbox, el link de la hoja de aceptación abre la versión anterior.

## Pendientes
- [ ] Reemplazar el PDF en Dropbox conservando el link — usuaria.
- [ ] Confirmar que el cambio de fecha y la plantilla de WhatsApp RENC están en producción — usuaria.

## Cómo validar
1. Abrir ambos PDF: sin la bajada en la portada; en el detalle, página 6, "fechas de fin del viaje".

## Datos que pueden quedar viejos
No aplica.
