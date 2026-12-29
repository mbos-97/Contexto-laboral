# Tolkeyen PriceList: tamaños para Novedades en celular

- **Fecha:** 2026-12-29
- **Proyecto / cliente:** Tolkeyen — Tarifario Web (PriceList)
- **Actualiza a:** complementa [verificación cover en destinos](2026-12-29-tolkeyen-pricelist-verificacion-cover-destinos.md)

## Objetivo
Definir el tamaño del logo y la tipografía de la tarjeta principal de Novedades en celular, y el peso de las imágenes de destinos.

## Estado final
Recomendación dada; requiere desarrollo.

## Decisiones y por qué
- Medidas actuales a 390 px: logo 260×94, "NOVEDADES" 20 px, título 32/38 px, margen interno 24 px, tarjeta de 313 px de alto. [datos]
- Recomendado: logo 150 px de ancho, "NOVEDADES" 13 px, título 20/26 px, margen interno 16 px. La tarjeta baja a 186 px y el título queda en 2 líneas, a 390 y 360 px. [datos]
- Imágenes de destinos de 4000×440: JPG calidad 80-85, 300 a 500 KB, máximo 700 KB (valores de referencia, sin medir velocidad). [hipótesis]

## Archivos, tablas y objetos relevantes
- `page?v=news`, tarjeta `.contacto-card`; el logo tiene `max-width: 260px` en el HTML.
- Softur.Serenity: no se consultó (se midió en el sitio).

## Cambios hechos
Ninguno: prueba temporal en el navegador.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- `.contacto-card` también la usan las tarjetas de novedades: aplicar el cambio sólo a la tarjeta principal.

## Pendientes
- [ ] Pedir el ajuste a desarrollo — comercial.
- [ ] En celular se superponen los logos de Tolkeyen y de la agencia en el encabezado — desarrollo.
- [ ] Revisar textos con "?" en lugar de tildes en algunas novedades.

## Cómo validar
Abrir Novedades en celular (360 a 390 px): título en 2 líneas y tarjeta de unos 186 px.

## Datos que pueden quedar viejos
- Medidas actuales — (foto al 2026-12-29)
