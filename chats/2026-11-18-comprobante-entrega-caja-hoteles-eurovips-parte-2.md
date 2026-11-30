# Comprobante Caja de Hoteles Eurovips: sin texto de aceptación ni mención de postventa

- **Fecha:** 2026-11-18
- **Proyecto / cliente:** Softur — interfaz de hoteles, cliente Eurovips
- **Actualiza a:** [2026-11-18-comprobante-entrega-caja-hoteles-eurovips.md](2026-11-18-comprobante-entrega-caja-hoteles-eurovips.md)

## Objetivo
Aplicar los cambios que pidió la usuaria sobre la versión 1.

## Estado final
Terminado. Siguen siendo 2 páginas (.docx y .pdf, mismo nombre; reemplazan a la versión 1).

## Decisiones y por qué
- En este comprobante se quita de la portada el texto estándar de aceptación ("Estimado Cliente" … "EQUIPO DE SOFTUR"). La portada queda con encabezado, título, bajada y tabla de datos. Lo pidió la usuaria para este documento; no se sabe si aplica a los próximos. `[decisión]`
- "A tener en cuenta": el segundo punto queda "El alcance es el dominio Hoteles. No incluye circuitos." Se borra la mención a la postventa (vouchers, facturas y gastos de cancelación). `[decisión]`
- Portada: el encabezado pasa a "Comprobante de entrega" (en vez de "Comprobante de aceptación de requerimiento") y la bajada queda "Conector con la API Drawbridge de Eurovips." `[decisión]`

## Archivos, tablas y objetos relevantes
- `Entregables/Comprobante de entrega - Interfaz Caja de Hoteles - Eurovips (marca Softur).docx` y `.pdf`.
- No se consultó Softur.Serenity.

## Cambios hechos
- Se editó `word/document.xml` del paquete y se regeneraron los documentos.

## Errores y cómo se resolvieron
- No aplica.

## Riesgos
- Sin el texto de aceptación, el documento no fija el plazo de 7 días para reclamos. `[datos]`

## Pendientes
- [ ] Confirmar con el desarrollador el código de destino del search, el uso de Idempotency-Key y la evidencia de pruebas en testing — usuaria.

## Cómo validar
1. Abrir el PDF: la portada dice "Comprobante de entrega", la bajada termina en "Eurovips." y la portada termina en la tabla de datos; en 04 el segundo punto dice "No incluye circuitos."

## Datos que pueden quedar viejos
- Fecha del comprobante 18/11/2026 — (foto al 2026-11-18)
