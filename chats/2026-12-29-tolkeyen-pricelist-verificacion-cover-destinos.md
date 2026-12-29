# Tolkeyen PriceList: verificación del ajuste de imágenes de destinos

- **Fecha:** 2026-12-29
- **Proyecto / cliente:** Tolkeyen — Tarifario Web (PriceList)
- **Actualiza a:** [nitidez de imágenes de destinos](2026-12-23-tolkeyen-pricelist-nitidez-imagenes-destinos.md)

## Objetivo
Verificar que la imagen de cada destino del home se ajuste al ancho de la tarjeta y quede centrada.

## Estado final
Terminado: se cumple en las dos tarjetas (Ushuaia y Calafate).

## Decisiones y por qué
- `.destination-card` ya tiene `background-size: cover` y `background-position: center center`. Antes era `auto`. [datos]
- Verificado a 390 px y 1440 px de ancho: la imagen cubre la tarjeta sin huecos. [datos]
- El alto de la tarjeta es 160 px (el 2026-12-23 se midió 220 px). [datos]
- Las imágenes siguen siendo de 2000×220 px. [datos]

## Archivos, tablas y objetos relevantes
- `iTraffic_Tolkeyen.PriceList/Agents/00197/css/styles.css`, regla `.destination-card`.
- Softur.Serenity: no se consultó (se midió en el sitio).

## Cambios hechos
Ninguno en el sitio.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con `cover`, en pantallas angostas se recortan los costados de la foto: conviene el motivo principal al centro.

## Pendientes
- [ ] Opcional: cargar imágenes de 4000×440 px para más nitidez — comercial.

## Cómo validar
En el home, inspeccionar `.destination-card` y cambiar el ancho de la ventana.

## Datos que pueden quedar viejos
- Alto de tarjeta 160 px e imágenes 2000×220 — (foto al 2026-12-29)
