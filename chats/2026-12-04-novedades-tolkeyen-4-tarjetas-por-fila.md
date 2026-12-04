# Página "Novedades" de Tolkeyen: 4 tarjetas por fila

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** Tolkeyen Patagonia — tarifario web (iTRAFFIC PriceList)
- **Actualiza a:** [2026-12-03-novedades-tolkeyen-pagina-tarjetas-parte-4.md](2026-12-03-novedades-tolkeyen-pagina-tarjetas-parte-4.md)

## Objetivo
Mostrar las tarjetas de a 4 por fila.

## Estado final
Terminado (versión vigente). **No está publicado en el sitio.**

## Decisiones y por qué
- 4 tarjetas por fila en computadora; si hay más, siguen en la fila de abajo. [decisión]
- 2 por fila por debajo de 1200 px de ancho y 1 en celular, para que el texto se lea. [hipótesis]
- Se sumó una cuarta tarjeta ficticia (Torres del Paine) para completar la fila. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/Novedades_Tolkeyen_Tarjetas.html`.
- Softur.Serenity: no se consultó.

## Cambios hechos
Sólo el archivo de Entregables.

## Errores y cómo se resolvieron
- Edge headless dejó de guardar capturas con rutas con barra invertida — se usó `--screenshot=C:/...` con barras comunes.

## Riesgos
- Las tarjetas 2, 3 y 4 tienen texto ficticio: reemplazarlo antes de publicar.

## Pendientes
- [ ] Definir con Tolkeyen las novedades reales — comercial.
- [ ] Pasar el HTML a desarrollo — comercial.

## Cómo validar
Abrir el .html en pantalla ancha: 4 tarjetas en una fila (probado a 1400, 800 y 390 px).

## Datos que pueden quedar viejos
No aplica.
