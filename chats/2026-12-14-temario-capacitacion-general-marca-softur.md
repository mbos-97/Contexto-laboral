# Temario de capacitación general con marca Softur

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur — material genérico de capacitación (iTRAFFIC)
- **Actualiza a:** No aplica

## Objetivo
Pasar el "NUEVO TEMARIO GENERAL CAPACITACION.docx" (Descargas) a la versión con marca Softur.

## Estado final
Terminado. `Trabajo/Entregables/Temario de capacitacion general (marca Softur).docx` (+ `.pdf`), 2 páginas.

## Decisiones y por qué
- Estructura: portada con banda Tinta + logo, kicker "iTRAFFIC · Capacitación", título "Temario de capacitación general", intro original como bajada y recuadro "Datos de la capacitación" (6 jornadas, usuarios referentes, entorno de Softur en modo prueba, 100% funcionalidades existentes); secciones 01 Entorno de trabajo, 02 Esquema, 03 Recomendaciones (en recuadro), 04 Cronograma (página 2) y 05 Resumen. `[decisión]` (criterio propio)
- Cronograma en tabla Día / Módulo / Temas, con el día combinado verticalmente y fondo Arena alternado por día; temas alineados a la izquierda (justificado dejaba huecos). Contenido igual al original, sólo normalizado (minúsculas, "y" final, acentos). `[decisión]`
- Cambios de texto: "Enfóquese" → "Enfocate" (voseo del manual); "periodo" → "período"; en el resumen se quitó "Decena" de la lista de módulos (no aparece en el cronograma; parece error). `[decisión]` (avisado a la usuaria)

## Archivos, tablas y objetos relevantes
- Origen: `Downloads/NUEVO TEMARIO GENERAL CAPACITACION.docx` (sin tocar).
- Base del paquete Word: `Entregables/Plan de trabajo - Visita presencial - Aymara (marca Softur).docx` (estilos, fuentes, logo, encabezado y pie). Se cambiaron encabezado ("iTRAFFIC / Temario de capacitación general") y pie ("Softur / Capacitación general · Uso confidencial").
- Softur.Serenity: no se consultó (no se agregaron datos de producto).

## Cambios hechos
- Se creó el .docx y el .pdf (generador en scratchpad, no persiste: `gen_temario.ps1`).

## Errores y cómo se resolvieron
- El encabezado del paquete base decía "Plan de trabajo · Aymara" — al reutilizar un paquete, reemplazar también `header1.xml`, no sólo el pie.
- Quedaban 2 viñetas en una 3.ª página — se achicó el padding de la tabla, se ensanchó la columna de temas y se compactaron las viñetas del resumen.

## Riesgos
- "Integraciones" figura en el resumen como módulo, pero en el cronograma sólo aparece dentro de Ventas 3 (interfaces). `[hipótesis]`

## Pendientes
- [ ] Confirmar con la usuaria si "Decena" era un módulo real que faltaba en el cronograma.

## Cómo validar
1. Abrir el PDF: 2 páginas; portada con recuadro de datos; página 2 con cronograma de 6 días y resumen de 7 viñetas.

## Datos que pueden quedar viejos
- Temario de 6 jornadas — (foto al 2026-12-14)
