# Maqueta: solapa Textgen de Editar Reserva con checkboxes "Despublicar"

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** iTRAFFIC – Editar Reserva, solapa Textgen (cliente no indicado)
- **Actualiza a:** No aplica

## Objetivo
Generar una imagen de la solapa Textgen de Editar Reserva con un campo nuevo debajo de "Texto libre IT" con dos casillas: "Despublicar it receptivo" y "Despublicar Day by Day".

## Estado final
Terminado. PNG generado sobre la captura original enviada por el usuario.

## Decisiones y por qué
- Se editó la captura real (no se rearmó en HTML), dibujando las dos casillas en el espacio en blanco bajo "Texto libre IT" con PowerShell + System.Drawing (no hay Python instalado). Mismo azul de etiqueta (RGB 17,35,131) y fuente Segoe UI 16 px. [datos]
- Las casillas van destildadas, una debajo de la otra. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/maqueta-textgen-despublicar-checkboxes.png`
- Softur.Serenity: no se consultó (pedido sólo visual).

## Cambios hechos
- Creado el PNG indicado.

## Errores y cómo se resolvieron
- Python no disponible — se usó System.Drawing desde PowerShell.

## Riesgos
No aplica.

## Pendientes
No aplica.

## Cómo validar
Abrir el PNG y ver las dos casillas debajo del cuadro "Texto libre IT".

## Datos que pueden quedar viejos
No aplica.
