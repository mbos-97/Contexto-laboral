# Clavis y PriceList Caracol: tamaño de imágenes de servicios

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Caracol Turismo — Clavis (iTRAFFIC)
- **Actualiza a:** No aplica

## Objetivo
Definir qué tamaño deben tener las imágenes de servicios cargadas en iTRAFFIC para que se vean bien en Clavis: la miniatura del listado de resultados y la portada del detalle del servicio.

## Estado final
Terminado. Medido en el sitio publicado (caracol.itraffic.com.ar/itraffic_caracol.clavis), búsqueda de servicios en IGR para el 15/12/2026.

## Decisiones y por qué
- Listado de resultados: la imagen se muestra con **alto fijo de 270 px** y ancho proporcional, alineada a la **izquierda** y recortada a la derecha dentro de una caja de 287×270 (pantalla 1440) a 394×270 (pantalla 1920). En móvil la caja es 16:9 (623×350) y la imagen se estira para llenarla (no la recorta). [datos]
  - CSS: `.hotel-list-page .item-service .thumb div {height:270px; overflow:hidden}` y `... img {height:100%; left:-25%}`; el `left:-25%` no aplica porque la imagen es `position: static`. [datos]
- Portada del detalle (carrusel `.service-images .big`, owl-carousel): imagen de fondo con `background-size: cover` centrada. **Alto fijo 500 px** en escritorio: 1395×500 (1440) y 1875×500 (1920). En móvil 345×600 (vertical). [datos]
- PriceList (`iTraffic_Caracol.PriceList/excursiones/`, Mercado Nacional, Iguazú): usa las mismas imágenes de `IMAGENSERVICIOs` en un carrusel owl con cajas de **270×200** (`background-size: cover`, centrado), medido a 1440 px. [datos]
- Zona visible en los tres lugares, sobre una imagen 1920×1080: en horizontal entre x≈650 y x≈1150 (la limitan la portada en móvil, centrada, y el listado de Clavis, alineado a la izquierda); en vertical entre y≈285 y y≈795 (la limita la portada de escritorio). [datos]
- Recomendación (que sirva para Clavis y PriceList): imágenes **horizontales 16:9, 1920×1080 px** (mínimo 1280×720), JPG optimizado (< 500 KB). Sujeto principal al **centro**, con margen arriba/abajo (escritorio recorta a una franja ~3,75:1) y a los costados (móvil recorta a vertical). Para el listado conviene que lo importante no quede en el tercio derecho (escritorio muestra sólo el 60–80 % izquierdo). [decisión sugerida, pendiente de validar con el cliente]

## Archivos, tablas y objetos relevantes
- Carpeta de imágenes: `iTraffic_Caracol_LOCAL/upload/IMAGENSERVICIOs/<grupo>/<idservicio>_<hash>.jpg`.
- Servicio de ejemplo 00018590: imágenes cargadas de 2736×1539, 2315×1544, 1000×667 y 1024×614.
- No se consultó Softur.Serenity: el front de Clavis no está en ese repo; todo se midió en el navegador.

## Cambios hechos
No aplica (sólo relevamiento).

## Errores y cómo se resolvieron
- El botón Buscar del home volvía al home sin resultados — con fecha del día siguiente no hay disponibilidad — se buscó desde /services con la fecha 15/12/2026 (la del link del servicio).

## Riesgos
- Imágenes muy chicas (1000×667) se ven pixeladas en la portada de 1875 px de ancho.
- En móvil, la miniatura del listado se estira (fill): una imagen no 16:9 se deforma.

## Pendientes
- [ ] Pedir a desarrollo que la miniatura del listado de Clavis use `object-fit: cover` centrado, como el PriceList y la portada — Softur.

## Cómo validar
Cargar una imagen 1920×1080 en un servicio, buscarlo en Clavis y revisar listado y detalle en escritorio y móvil.

## Datos que pueden quedar viejos
- Medidas de cajas (270 px alto listado, 500 px alto portada, 600 px móvil) — (foto al 2026-11-20)
