# Tolkeyen PriceList: pie de página en celular

- **Fecha:** 2026-12-29
- **Proyecto / cliente:** Tolkeyen — Tarifario Web (PriceList)
- **Actualiza a:** complementa [Capacitaciones en celular](2026-12-29-tolkeyen-pricelist-capacitaciones-movil-tamanos.md)

## Objetivo
Ver si el pie de página puede quedar en una sola línea en celular.

## Estado final
Recomendación dada; requiere desarrollo.

## Decisiones y por qué
- El texto completo en una línea a 360 px exige letra de 6 px: ilegible. Hoy usa 11,2 px, dos columnas y 82 px de alto. [datos]
- Recomendado: dos líneas centradas a 11 px, interlineado 17 px, margen vertical 12 px; alto 58 px. Línea 1: "©2026 Tolkeyen Patagonia. Lic. E.V.yT.: Legajo Nº 11938". Línea 2: "Ushuaia – Tierra del Fuego · Términos & Condiciones". Probado a 360 px. [datos]
- Alternativa en una línea: "©2026 Tolkeyen Patagonia · Legajo Nº 11938 · Términos & Condiciones" a 10 px (318 px calculados, sin probar en pantalla) con margen lateral de 12 px. [hipótesis]

## Archivos, tablas y objetos relevantes
- `footer.py-4.bg-dark` del PriceList.
- Softur.Serenity: no se consultó (se midió en el sitio).

## Cambios hechos
Ninguno: prueba temporal en el navegador.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- La versión de una línea quita "Lic. E.V.yT." y la localidad: Tolkeyen debe confirmar que puede omitirlos.

## Pendientes
- [ ] Pedir el ajuste a desarrollo junto con Novedades y Capacitaciones — comercial.

## Cómo validar
Abrir cualquier solapa a 360 px: pie en dos líneas centradas.

## Datos que pueden quedar viejos
- Texto y medidas del pie — (foto al 2026-12-29)
