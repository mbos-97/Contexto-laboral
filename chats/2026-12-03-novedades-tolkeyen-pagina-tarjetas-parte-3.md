# Página "Novedades" de Tolkeyen con 3 tarjetas y box

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Tolkeyen Patagonia — tarifario web (iTRAFFIC PriceList)
- **Actualiza a:** [2026-12-03-novedades-tolkeyen-html-cerro-castor-parte-2.md](2026-12-03-novedades-tolkeyen-html-cerro-castor-parte-2.md)

## Objetivo
Página con el estilo de Capacitaciones y 3 tarjetas de novedades; al tocar una, se abre un box con su contenido.

## Estado final
Bloque HTML terminado. **No está publicado en el sitio.**

## Decisiones y por qué
- Tarjeta 1: Pre venta Cerro Castor 2027, con la Fuente HTML ya armada. [decisión]
- Tarjetas 2 y 3 (navegación al atardecer, horarios al Glaciar Perito Moreno): inventadas a pedido de la usuaria, sin precios. [decisión]
- Box con `<dialog>` nativo, sin librerías; cierra con la X, con Esc o tocando afuera. [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/Novedades_Tolkeyen_Tarjetas.html`: bloque entre los comentarios INICIO y FIN; el contenido de cada box está en `nov-cuerpo`.
- Softur.Serenity: no se consultó en esta parte.

## Cambios hechos
Sólo archivos en Entregables.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Las tarjetas 2 y 3 son ficticias: no publicarlas sin reemplazar el texto.
- El bloque lleva `<style>` y `<script>`: no sirve para pegar en Fuente HTML de BannerPage; lo tiene que insertar desarrollo.
- El contenido está fijo en el HTML; tomarlo de BannerPage requiere desarrollo. [hipótesis]

## Pendientes
- [ ] Definir con Tolkeyen las novedades reales — comercial.
- [ ] Pasar el HTML a desarrollo si se aprueba — comercial.

## Cómo validar
Abrir el .html y tocar cada tarjeta (probado a 1400 y 390 px).

## Datos que pueden quedar viejos
- Tarifas Cerro Castor 2027, validez 31/01/2027 — (foto al 2026-12-03)
