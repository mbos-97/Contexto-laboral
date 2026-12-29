# Tolkeyen PriceList: tamaños para Capacitaciones en celular

- **Fecha:** 2026-12-29
- **Proyecto / cliente:** Tolkeyen — Tarifario Web (PriceList)
- **Actualiza a:** complementa [Novedades en celular](2026-12-29-tolkeyen-pricelist-novedades-movil-tamanos.md)

## Objetivo
Definir los textos de Capacitaciones en celular, con el mismo criterio que Novedades.

## Estado final
Recomendación dada; requiere desarrollo.

## Decisiones y por qué
- Medidas actuales a 360 px: "CAPACITACIONES" 17,6 px, título 48 px (se sale de la tarjeta), párrafos 18,4/33 px, mail 20 px, margen interno 48 px, tarjeta de 2169 px de alto. [datos]
- Recomendado: "CAPACITACIONES" 13 px negrita, título 20/26 px negrita, párrafos 15/23 px, mail 15 px, margen interno 16 px. El título queda en 3 líneas y la tarjeta baja a 932 px (360 px) y 840 px (390 px). [datos]
- Recuadro "Contactanos": margen interno 16 px (con 24 px el mail excede 3 px a 360 px; el valor de 16 no se probó). [hipótesis]

## Archivos, tablas y objetos relevantes
- `page?v=training`, tarjeta `.contacto-card.p-5`; el título tiene `font-size:3rem` escrito en el HTML.
- Softur.Serenity: no se consultó (se midió en el sitio).

## Cambios hechos
Ninguno: prueba temporal en el navegador.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- El tamaño del título está en línea: hay que quitarlo del HTML o usar `!important` en la regla para celular.

## Pendientes
- [ ] Pedir el ajuste a desarrollo junto con Novedades — comercial.

## Cómo validar
Abrir Capacitaciones a 360 px: título en 3 líneas, sin texto fuera de la tarjeta.

## Datos que pueden quedar viejos
- Medidas actuales — (foto al 2026-12-29)
