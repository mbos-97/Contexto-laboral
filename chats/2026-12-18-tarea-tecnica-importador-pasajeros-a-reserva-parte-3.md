# Tarea técnica: importador de pasajeros a reserva — parte 3 (sin validar duplicado ni edad)

- **Fecha:** 2026-12-18
- **Proyecto / cliente:** Softur / iTRAFFIC — desarrollo
- **Actualiza a:** [2026-12-14-tarea-tecnica-importador-pasajeros-a-reserva-parte-2.md](2026-12-14-tarea-tecnica-importador-pasajeros-a-reserva-parte-2.md)

## Objetivo
Cerrar los dos pendientes y pasar el texto completo de la tarea en el chat.

## Estado final
Terminado: texto completo (7 columnas, con nacionalidad) entregado en el chat. El .docx/.pdf de Entregables sigue sin nacionalidad.

## Decisiones y por qué
- No se valida si el pasajero ya existe por documento: se crea siempre uno nuevo en `Pasajero`. `[decisión]` (usuaria)
- No se valida la fecha de nacimiento contra el tipo de pax (ADU/CHD/INF). `[decisión]` (usuaria)

## Archivos, tablas y objetos relevantes
- Texto base extraído de `Entregables/Tarea tecnica - Importador de pasajeros a reserva (marca Softur).docx`. Sin consultas nuevas a Softur.Serenity.

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Reimportar el mismo archivo duplica pasajeros en el maestro y en la reserva. `[hipótesis]`

## Pendientes
No aplica.

## Cómo validar
La tarea aclara explícitamente que no se validan duplicados ni edad.

## Datos que pueden quedar viejos
No aplica.
