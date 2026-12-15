# Propuesta comercial WS iTRAFFIC (TSA) pasada a la marca Softur

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** Trips South America (TSA)
- **Actualiza a:** No aplica

## Objetivo
Pasar `CLIENTES\TSA\P - WS iTRAFFIC TSA.docx` (propuesta del Web Service de iTRAFFIC para recibir reservas externas) a la marca Softur.

## Estado final
Terminado: `Entregables\Propuesta comercial - WS iTRAFFIC - TSA (marca Softur).docx` (+ `.pdf`), 3 páginas (portada + 2). Revisado página por página.

## Decisiones y por qué
- Sólo formato: texto literal leído por programa del original (incluye errores). `[decisión]` (regla vigente)
- Portada modelo de propuestas (banda Tinta con logo, título, producto en naranja, línea de datos, "Uso Confidencial", banda Terracota con el cliente). La tabla "Versiones del Documento" pasó a la línea de datos de la portada (VERSIÓN · FECHA · AUTOR · VENCIMIENTO); la columna "Cambios" (vacía, "-") no se incluyó. `[decisión]` (criterio propio)
- El subtítulo original "WebSevice iTRAFFIC — Prestigio" se repartió: "— WebSevice iTRAFFIC —" como producto y "PRESTIGIO" en la banda del cliente, tal como dice el original. `[decisión]` (avisado a la usuaria)
- Secciones 01–09 con el título del original en mayúsculas; sólo salto de página después de la portada. Tablas con encabezado Tinta; "Precios en USD…" y la nota (*) en letra chica, como las aclaraciones de precio de las propuestas. Links de Dropbox como hipervínculos. Cuerpo a 10 pt para que entre en 2 páginas interiores. `[decisión]`

## Archivos, tablas y objetos relevantes
- Origen: `C:\Users\mbos\OneDrive\Desktop\CLIENTES\TSA\P - WS iTRAFFIC TSA.docx` (sin tocar; versión 1.0 del 23/09/2026, vence 23/10/26).
- Paquete base: `CLIENTES\CONTRASTES\Propuesta comercial - iCONNECT B2B - Contrastes (marca Softur).docx` (portada, estilos, fuentes, encabezado, pie). Se quitaron las imágenes de Contrastes.
- Softur.Serenity: no se consultó (sólo formato, sin datos de producto).

## Cambios hechos
- Se creó el .docx y el .pdf (generador en scratchpad, no persiste: `gen_ws_tsa.ps1`).

## Errores y cómo se resolvieron
- La fecha y el autor se cortaban en la portada: se ensancharon las celdas de la línea de datos.
- "09 Confidencialidad" quedaba sola en una 4.ª página y la tabla de forma de pago se partía: se ajustaron espaciados, cuerpo a 10 pt y las tablas quedan enteras (keepNext).

## Riesgos
- El original dice "Prestigio" en el título, pero es la carpeta de TSA y su pie decía "Trips South America": probable resto de la propuesta de Prestigio. También "WebSevice" (falta la r). No se corrigió. `[hipótesis]`
- La propuesta original venció el 23/10/26. `[datos]`

## Pendientes
- [ ] Confirmar con la usuaria si la banda del cliente va "TRIPS SOUTH AMERICA" en vez de "PRESTIGIO", si se corrige "WebSevice" y si se actualizan fecha/vencimiento.

## Cómo validar
1. Abrir el PDF: 3 páginas; comparar el texto con el original, palabra por palabra.

## Datos que pueden quedar viejos
- Setup USD 1200; 60 % / 40 % (USD 720 / 480); 20 a 30 días; 90 días de soporte para una integración (foto al 2026-12-15).
