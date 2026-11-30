# Word de Condiciones Tarifarias Tolkeyen 2026-2027 con estilo del tarifario web

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Tolkeyen Patagonia — tarifario web
- **Actualiza a:** Relacionada con [tarjetas de contacto](2026-11-30-tarjetas-contacto-tolkeyen-estilo-tarifario.md)

## Objetivo
Pasar a Word la página "Condiciones tarifarias" de la presentación, con los colores y la tipografía del tarifario web.

## Estado final
Terminado. Una página A4.

## Decisiones y por qué
- Banda superior azul #34568A con el título, la temporada y "Tolkeyen Patagonia / TURISMO" en texto. No se usó el logo porque en la captura estaba en muy baja resolución. [decisión]
- Títulos de sección en azul #015287 con línea inferior #34568A; datos bancarios en un recuadro celeste #EAF0F8 con borde izquierdo azul. [decisión]
- Tipografía Arial, porque Roboto (la del sitio) no está instalada en la PC. [hipótesis]
- Retoques de redacción sin cambiar el sentido: "3ros" → "terceros", "nación" → "Nación", "p resente" → "presente". [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/Condiciones_Tarifarias_Tolkeyen_2026-2027.docx`

## Cambios hechos
- Documento generado con Word por automatización COM (PowerShell 7); se revisó exportándolo a PDF.

## Errores y cómo se resolvieron
- Las variables de PowerShell no distinguen mayúsculas (`$TEXT` = `$text`) — se renombró la constante de color.
- COM no aceptaba tamaños decimales sin cast — se usó `[single]`.

## Riesgos
- El documento tiene los datos bancarios del cliente: compartirlo solo por los canales del cliente.

## Pendientes
No aplica.

## Cómo validar
Abrir el .docx y compararlo con la página 7 de la presentación original: mismas cláusulas, porcentajes y datos bancarios.

## Datos que pueden quedar viejos
- Temporada — 2026-2027 — (foto al 2026-11-30)
