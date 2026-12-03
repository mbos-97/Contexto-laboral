# Tolkeyen PriceList: maqueta del home con un solo banner a todo el ancho

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Tolkeyen — iTRAFFIC PriceList (Tarifario Web)
- **Actualiza a:** No aplica (relacionada: [2026-11-20-tolkeyen-pricelist-home-logos.md](2026-11-20-tolkeyen-pricelist-home-logos.md))

## Objetivo
Reemplazar las tres imágenes iguales del bus, al pie del home, por un solo banner horizontal como el de Ushuaia.

## Estado final
Terminado como **maqueta visual**; el sitio no cambió.

## Decisiones y por qué
- Mismo ancho, alto y bordes redondeados que el banner de Ushuaia en la captura (1841×275). [decisión]
- Encuadre vertical al 54% para que se lea "TURISMO" en el bus. [decisión]

## Archivos, tablas y objetos relevantes
- Las tres imágenes son un único banner que el carrusel (`.big.hm.owl-carousel`) clona para llenar tres lugares. [datos]
- Foto original: 1200×800, en `iTraffic_Tolkeyen/upload/IMAGENBANNERs`. [datos]
- Entregables: `Tolkeyen-PriceList-home-maqueta-banner-unico.png` y `Tolkeyen-PriceList-banner-bus-1841x275.png`.
- Softur.Serenity: se buscó "pricelist" en los .cshtml, sin resultados. [código]

## Cambios hechos
Ninguno en el sitio ni en código. Sólo maqueta en el navegador y archivos en Entregables.

## Errores y cómo se resolvieron
- Con la captura sola la foto salía pixelada — se usó la foto original del sitio, con la sesión abierta por la usuaria.

## Riesgos
- Subir sólo la imagen recortada no alcanza: el carrusel seguiría mostrando tres lugares. Desarrollo debe pasarlo a un ítem por vista. [hipótesis]

## Pendientes
- [ ] Pasar el cambio a desarrollo si se aprueba la maqueta — comercial.

## Cómo validar
Abrir la maqueta en Entregables y compararla con el pie del home actual.

## Datos que pueden quedar viejos
- Un solo banner cargado en el home — (foto al 2026-12-03)
