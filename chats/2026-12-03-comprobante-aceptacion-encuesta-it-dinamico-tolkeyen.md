# Comprobante de aceptación (sólo parte formal): encuesta del IT dinámico de Tolkeyen

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Softur — iTRAFFIC / IT dinámico, cliente Tolkeyen
- **Actualiza a:** [2026-11-30-comprobante-entrega-encuesta-it-dinamico-tolkeyen.md](2026-11-30-comprobante-entrega-encuesta-it-dinamico-tolkeyen.md)

## Objetivo
Tener sólo la hoja formal de aceptación del requerimiento, con el link al detalle de los desarrollos.

## Estado final
Terminado: 1 página en Word y PDF. No se envió al cliente.

## Decisiones y por qué
- La hoja formal va separada del instructivo: texto estándar de aceptación y una línea con el link al PDF de los desarrollos, que la usuaria subió a Dropbox. `[decisión]`

## Archivos, tablas y objetos relevantes
- Entregables: `Comprobante de aceptacion - Ajustes encuesta IT dinamico - Tolkeyen (marca Softur).docx` y `.pdf`. Base: comprobante de descarga múltiple de facturas.
- Softur.Serenity: commit `c38a1f2e95` (2026-11-30 17:27), `MessageWspProccessFromNotificacion.sql`: el recordatorio RENC filtra por `Reserva.Fec_fin` (fin del viaje), ya no por `Fec_sal`. `[código]`

## Cambios hechos
- Se creó el documento. El comprobante del 30/11 no se modificó. Sin cambios en Softur.Serenity.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- El Word del 30/11 dice en el punto 9 "rango de fechas de salida", anterior al cambio a fecha de fin. El PDF de Dropbox no se revisó y puede decir lo mismo. `[hipótesis]`

## Pendientes
- [ ] Corregir el punto 9 (fechas de fin del viaje) y reemplazar el PDF en Dropbox — a definir por la usuaria.
- [ ] Confirmar que el cambio de fecha y la plantilla de WhatsApp RENC están en producción — usuaria.

## Cómo validar
1. Abrir el PDF: una página, con el link al documento y el correo de administración.

## Datos que pueden quedar viejos
- Link de Dropbox vigente — (foto al 2026-12-03)
