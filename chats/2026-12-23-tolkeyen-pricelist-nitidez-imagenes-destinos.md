# Tolkeyen PriceList: por qué se ven borrosas las imágenes de destinos

- **Fecha:** 2026-12-23
- **Proyecto / cliente:** Tolkeyen — Tarifario Web (PriceList)
- **Actualiza a:** complementa [manual Tarifario Web v1](2026-11-17-manual-tarifario-web-v1-parte-2.md)

## Objetivo
Definir medida y peso ideales de las imágenes de destinos para que se vean nítidas.

## Estado final
Respondido. No se modificó nada.

## Decisiones y por qué
- Imágenes actuales: Calafate 2000×220, 113 KB; Ushuaia 2000×220, 56 KB. JPG con calidad estimada 80 y color submuestreado 4:2:0. [datos]
- La tarjeta (`.destination-card`) usa `background-size: auto` con 220 px de alto: la imagen va a tamaño real. Subirla más grande no la hace más nítida: se ve sólo la esquina superior izquierda. [datos]
- Con la escala de Windows al 125 % o más, el navegador la agranda y se ve borrosa aunque esté bien exportada. [datos]
- Sin desarrollo: 2000×220 px, JPG calidad 90-95, 150 a 250 KB, reducida desde la foto original.
- Con desarrollo (`background-size: cover` y centrada): 4000×440 px, JPG calidad 85-90, 400 a 700 KB. [hipótesis]

## Archivos, tablas y objetos relevantes
- Maestros › Localización › Ciudades › Imágenes (`upload/IMAGENCIUDADs`).
- Softur.Serenity: no se consultó (se midió en el sitio).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Cargar 4000×440 antes del cambio de estilo muestra la foto cortada.

## Pendientes
- [ ] Pedir a desarrollo `background-size: cover` en `.destination-card` — comercial.

## Cómo validar
Tras el cambio, cargar una imagen de 4000×440 y verla en un monitor al 125 %.

## Datos que pueden quedar viejos
- Medidas y pesos de las imágenes — (foto al 2026-12-23)
