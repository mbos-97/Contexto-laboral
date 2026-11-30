# Itinerario RA3741: reemplazo de "Aliwen" por "Softur" en el PDF

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Softur — itinerario/voucher (Travel Itinerary, generado con IronPdf) de la reserva RA3741
- **Actualiza a:** No aplica

## Objetivo
Cambiar en el PDF del itinerario todas las menciones de "Aliwen" / "Aliwen Incoming" por "Softur".

## Estado final
Terminado. PDF entregado en `Entregables/ITVW-rva-RA3741-2026.11.20-DESTINOS_I.pdf`.

## Decisiones y por qué
- "Aliwen Incoming" → "Softur" y "Aliwen" → "Softur"; en dominios `aliwenincoming` → `softur` (queda `www.softur.com`, `duty@softur.com.ar`, `calidad@softur.com.ar`). [decisión]
- Se editó el texto del PDF (no se regeneró desde el sistema): todas las letras de "Softur" ya estaban en las fuentes embebidas, se recalcularon posiciones y se recentró el pie. [datos]
- Los logos del PDF ya eran de Softur; no se tocaron. [datos]

## Archivos, tablas y objetos relevantes
- Original: `Downloads/ITVW-rva-RA3741-2026.11.20-DESTINOS_I.pdf` (2 páginas).
- Softur.Serenity: no se consultó (tarea de edición de documento).

## Cambios hechos
- 9 reemplazos en 8 líneas: párrafo de servicios pagos, "booking reference number", "booking Reference number", dos "(not provided by …)", razón social del pie, línea web/correo/emergencia y correo de calidad.

## Errores y cómo se resolvieron
- Sin Python/Node en la PC — se editó el PDF con un helper C# (Add-Type en PowerShell) y actualización incremental del PDF.

## Riesgos
- Siguen datos de Aliwen sin nombre: "SRL (E.V y T 12.961)" (legajo) y teléfono de emergencia 0054911 5720-9905. [datos]
- `www.softur.com` sale del reemplazo literal; el dominio de Softur es `softur.com.ar`. [hipótesis]
- No se pudo ver el PDF renderizado; se validó estructura y texto decodificado. [datos]

## Pendientes
- No aplica.

## Cómo validar
Abrir el PDF de Entregables y buscar "Aliwen": no debe aparecer; revisar espaciado de las líneas cambiadas y pie centrado.

## Datos que pueden quedar viejos
- Reserva RA3741, itinerario del 2026-11-20 — (foto al 2026-11-20)
