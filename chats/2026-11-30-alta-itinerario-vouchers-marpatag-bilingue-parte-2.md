# Alta del itinerario de vouchers Marpatag: capturas del formato sin datos de Aliwen

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Marpatag (código 05045) — itinerario de vouchers
- **Actualiza a:** [2026-11-30-alta-itinerario-vouchers-marpatag-bilingue.md](2026-11-30-alta-itinerario-vouchers-marpatag-bilingue.md)

## Objetivo
Sumar al alta capturas de cada parte del itinerario de vouchers, tomadas del formato estándar abierto por la usuaria, sin mostrar ningún dato de Aliwen.

## Estado final
Terminado. `Trabajo/Entregables/Alta Itinerario de vouchers - Marpatag (marca Softur) - con capturas.docx` y `.pdf` (9 páginas). Se generó con otro nombre porque el .docx original estaba abierto en Word.

## Decisiones y por qué
- Formato usado: `test.ringo.softur.com.ar/Travel.Itinerary.AI/itinerary?lang=en&typeview=itxvoucher&budget=0&id=407816` (formato `Agents/default`, logos de Softur, textos fijos de Aliwen). [datos]
- Tres figuras con círculos naranjas que indican la sección del formulario: Fig. 1 encabezado y bienvenida (03, 04), Fig. 2 título, días y servicios (05), Fig. 3 recomendaciones, cierre, firmas y pie (08). Recuadro "Figuras" en la portada explica los números. [decisión]
- Datos reemplazados antes de capturar: "Aliwen Incoming" → "Your Company"; mails y web de Aliwen → `yourcompany.com`; teléfonos de Aliwen → `0000-0000`; firma "Sales Manager" con nombre real → "NOMBRE Y APELLIDO"; pie con legajo → "YOUR COMPANY (License N° 00000) - City"; nombre del pasajero → "NOMBRE DEL PASAJERO". El script corta si queda "aliwen", "aliprandi" o el pasajero en el HTML. [decisión]
- Se ocultaron en la Fig. 3 los bloques largos (seguridad en Buenos Aires, decálogo, cita). [decisión]

## Archivos, tablas y objetos relevantes
- Mismo método que Latitud: `curl` del HTML, `<base href>` + CSS + círculos, Chrome headless `--screenshot` a 900 px con escala 2, recorte con System.Drawing.

## Cambios hechos
- Se crearon el .docx y el .pdf "con capturas" en `Entregables`. El archivo sin capturas quedó como estaba.

## Errores y cómo se resolvieron
- `<h4>` dentro de `<p>` no es HTML válido: el navegador lo saca del `<p>` y `p:has(h4)` no lo encuentra; seleccionar el `h4` directamente.
- Reemplazo "Aliwen Incoming" → "Your Company" generaba "Your Your Company": reemplazar primero las frases completas.

## Riesgos
- Las capturas muestran textos fijos del formato estándar (en inglés y orientados a Buenos Aires), no los de Marpatag. [hipótesis]

## Pendientes
- [ ] Al cerrar Word, decidir si el archivo "con capturas" reemplaza al anterior — usuaria.

## Cómo validar
Abrir el PDF: 9 páginas, figuras 1 a 3 en las secciones 03, 05 y 08, ningún texto "Aliwen".

## Datos que pueden quedar viejos
- Reserva de prueba usada — id 407816 (RA3769) — (foto al 2026-11-30)
