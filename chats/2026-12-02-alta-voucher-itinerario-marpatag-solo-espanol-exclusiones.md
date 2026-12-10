# Alta del voucher itinerario Marpatag: sólo en español, datos opcionales y exclusiones

- **Fecha:** 2026-12-02
- **Proyecto / cliente:** Marpatag (código 05045) — voucher itinerario
- **Actualiza a:** [2026-11-30-alta-itinerario-vouchers-marpatag-bilingue-parte-2.md](2026-11-30-alta-itinerario-vouchers-marpatag-bilingue-parte-2.md)

## Objetivo
Ajustar el alta sobre la versión "con capturas" que la usuaria ya había recortado.

## Estado final
Terminado. `Trabajo/Entregables/Alta voucher itinerario - Marpatag (marca Softur).docx` y `.pdf` (6 páginas). Es la versión vigente; las "Alta Itinerario de vouchers…" quedan como históricas.

## Decisiones y por qué
- El formato se llama **voucher itinerario** y el documento es el **"Alta del voucher itinerario"**. [decisión]
- Lo que Softur le explica al cliente va sólo en español; el cliente completa los textos en español e inglés. [decisión]
- La usuaria sacó las secciones Opcionales, Contenido destacado, Qué se carga en iTRAFFIC y Antes de enviar. Quedan 01 a 06 (Cierre pasó de 08 a 06, también en los círculos de las figuras 2 y 3). [decisión]
- Los datos de cada servicio son opcionales: pueden mostrarse o no. [decisión]
- El alta es el lugar donde el cliente indica las exclusiones que maneja hoy: "si X servicio está en la reserva, se muestra tal leyenda" (tabla servicio / leyenda en español / leyenda en inglés). [decisión]

## Archivos, tablas y objetos relevantes
- Los dos archivos de arriba. No se consultó Softur.Serenity (sólo se cambió redacción y estructura).

## Cambios hechos
- Se crearon el .docx y el .pdf con nombre nuevo; el archivo de la usuaria no se tocó.

## Errores y cómo se resolvieron
- PowerShell no distingue mayúsculas: `$P` (lista) chocaba con el parámetro `$p` — renombrar.
- `SetAttribute('space', <ns xml>)` genera un prefijo inválido y Word no abre el archivo — usar `SetAttribute('xml:space','preserve')`.

## Riesgos
- Las leyendas condicionales por servicio se configuran en la app del itinerario; confirmar el alcance con desarrollo. [hipótesis]

## Pendientes
No aplica.

## Cómo validar
Abrir el PDF: 6 páginas, secciones 01 a 06, sin explicaciones en inglés, tabla de exclusiones en la página 5.

## Datos que pueden quedar viejos
- Fecha de portada — 30/11/2026 — (foto al 2026-12-02)