# Clavis y PriceList Caracol: qué campo de imagen usa cada vista

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Caracol Turismo — Clavis y PriceList (iTRAFFIC)
- **Actualiza a:** [2026-11-20-clavis-caracol-tamano-imagenes-servicios.md](2026-11-20-clavis-caracol-tamano-imagenes-servicios.md)

## Objetivo
Saber en qué campo de iTRAFFIC se carga la portada de Clavis y dar dos tamaños al cliente.

## Estado final
Terminado.

## Decisiones y por qué
- iTRAFFIC: Maestros > Servicios > solapa Imágenes, campos Imagen, Imagen2 … Imagen10 (`IMAGENSERVICIO`…`IMAGENSERVICIO10`). [código]
- Portada del detalle en Clavis: carrusel con **Imagen3 a Imagen6**; la primera que se ve es Imagen3. Imagen e Imagen2 no aparecen en la portada. [datos] (servicio 18590)
- PriceList: carrusel desde **Imagen** (la primera) en adelante. [datos]
- Listado de resultados de Clavis: usa la primera imagen (Imagen). [hipótesis] (no se pudo confirmar porque venció la sesión de Clavis)
- Tamaños para el cliente: Imagen e Imagen2 (miniaturas de Clavis y PriceList): 1200×800 (3:2), mínimo 800×533, sin nada importante en el borde derecho. Imagen3 a Imagen6 (portada de Clavis): 1920×600, motivo al centro. [decisión sugerida]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/A_Maestros/Servicio/ServicioForm.generated.cs`, `ServicioDialog.ts` (TabImagenes), `Softur.Serene.Model/Modules/A_Maestros/Entities/ServicioRow.generated.cs` (columnas IMAGENSERVICIO*, carpeta `IMAGENSERVICIOs/`).

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si el servicio no tiene cargadas Imagen3 a Imagen6, la portada de Clavis queda sin foto o con otra. [hipótesis]

## Pendientes
- [ ] Confirmar con sesión de Clavis que el listado toma Imagen (la primera) — Softur.

## Cómo validar
Cargar fotos distintas en Imagen e Imagen3 de un servicio y revisar el listado y el detalle en Clavis.

## Datos que pueden quedar viejos
- Servicio 18590 tiene Imagen a Imagen6 cargadas — (foto al 2026-11-20)
