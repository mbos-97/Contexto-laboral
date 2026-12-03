# "Novedades" de Tolkeyen: código para Fuente HTML de BannerPage

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Tolkeyen Patagonia — iTRAFFIC, BannerPage (Observaciones Pricelist)
- **Actualiza a:** [2026-12-03-novedades-tolkeyen-html-cerro-castor.md](2026-12-03-novedades-tolkeyen-html-cerro-castor.md)

## Objetivo
Tener el código para pegar en BannerPage › Observaciones Web › Observaciones Pricelist › Fuente HTML.

## Estado final
Código entregado (versión vigente). Lo carga la usuaria; falta verlo en el tarifario.

## Decisiones y por qué
- Sólo tablas y estilos en línea, sin `<style>`, `<head>` ni `<div>`: el editor filtra el HTML. [código]
- Importes sin "USD" en cada celda (va en el título y en "Pase (USD)") para que las 13 columnas entren. [hipótesis]
- Sin logo ni foto: las imágenes del banner se cargan en la solapa Imagenes. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/Novedades_Tolkeyen_FuenteHTML.txt`.
- Softur.Serenity: `BannerPageForm.generated.cs` (campo `observaciones`, `HtmlContentEditor`), `Tables/BannerPage.sql` (`observaciones` NVARCHAR(max), sin límite práctico de largo), `Scripts/ckeditor`. [código]

## Cambios hechos
Sólo archivos en Entregables.

## Errores y cómo se resolvieron
- Primero se entregó una página HTML completa, que no sirve para este editor — se rehízo con estilos en línea.

## Riesgos
- La fuente y el ancho finales dependen de los estilos del tarifario web.

## Pendientes
No aplica.

## Cómo validar
Pegar en Fuente HTML, volver a la vista normal y revisar colores y tablas (probado con el CKEditor del repo).

## Datos que pueden quedar viejos
- Tarifas Cerro Castor 2027, validez 31/01/2027 — (foto al 2026-12-03)
