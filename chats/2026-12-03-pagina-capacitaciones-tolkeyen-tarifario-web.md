# Página "Capacitaciones" para el tarifario web de Tolkeyen, al estilo de Contacto

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Tolkeyen Patagonia — tarifario web (iTRAFFIC PriceList)
- **Actualiza a:** [2026-12-03-word-capacitaciones-tolkeyen.md](2026-12-03-word-capacitaciones-tolkeyen.md)

## Objetivo
Pasar el contenido de Capacitaciones a una página embebida en el tarifario, como la de Contacto.

## Estado final
Bloque HTML y maqueta terminados. **No está publicado en el sitio.**

## Decisiones y por qué
- HTML y no imagen: la página Contacto del sitio es HTML con tarjetas Bootstrap que se adaptan al ancho. [datos]
- Tarjeta principal con título, primer párrafo y foto; debajo, dos tarjetas con los otros párrafos. [decisión]
- Subtítulos "Actividades marítimas y terrestres" y "Nuestro Staff" agregados, con palabras del propio texto. [decisión]
- Estilos propios bajo la clase `.capacitaciones`, para no afectar otras páginas; foto incluida dentro del archivo. [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/Capacitaciones_Tolkeyen.html`: bloque marcado entre los comentarios INICIO y FIN.
- `Entregables/Tolkeyen-PriceList-maqueta-capacitaciones.png`: maqueta con encabezado y pie del sitio.
- Página de referencia: `iTraffic_Tolkeyen.PriceList/contacto/` (`.bg-primary-custom`, `.contacto-card`); fondo #2F528F, tarjetas con radio de 14 px, Roboto. [datos]
- Pedido del cliente: punto 2.3 de su devolución (17-11-26), título CAPACITACIONES en el menú lateral izquierdo, símil Contacto. [datos]
- Softur.Serenity: no se consultó (el PriceList no está en ese repo).

## Cambios hechos
Sólo archivos en Entregables. En el sitio no se modificó nada.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- La foto sale de una captura de baja resolución y se ve algo suave en pantallas grandes.

## Pendientes
- [ ] Pasar el HTML a desarrollo para crear la página y sumarla al menú lateral — comercial.
- [ ] Pedir a Tolkeyen la foto original — comercial.

## Cómo validar
Abrir el .html en el navegador y achicar la ventana: las tarjetas pasan a una columna (probado a 1892 y 390 px).

## Datos que pueden quedar viejos
- Estilos de la página Contacto — (foto al 2026-12-03)
