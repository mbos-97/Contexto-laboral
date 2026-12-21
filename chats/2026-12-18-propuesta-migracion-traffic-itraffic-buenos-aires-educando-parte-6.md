# Propuesta migración TRAFFIC a iTRAFFIC (Buenos Aires Educando) — reparametrización fuera de Implementación

- **Fecha:** 2026-12-18
- **Proyecto / cliente:** Migración de clientes TRAFFIC a iTRAFFIC — Buenos Aires Educando
- **Actualiza a:** [2026-12-18-propuesta-migracion-traffic-itraffic-buenos-aires-educando-parte-5.md](2026-12-18-propuesta-migracion-traffic-itraffic-buenos-aires-educando-parte-5.md)

## Objetivo
Sacar la reparametrización de la etapa 5. Implementación y reformular su texto (acompañamiento intensivo y dedicado + capacitación, no literal).

## Estado final
Completo: Word y PDF regenerados en Entregables (6 páginas). La etapa sigue en "20 hs" (la usuaria decidió dejarlo así).

## Decisiones y por qué
- Etapa 5: "Acompañamiento intensivo y dedicado de Softur en la puesta en marcha, junto con la capacitación del equipo en el uso de iTRAFFIC. Los desvíos se facturan de forma automática (ver Alcance e Inversión)." [decisión]
- La usuaria dijo que la reparametrización "iría en la parte de capacitación"; como la tabla ya no tiene etapa de capacitación, se pasó a la etapa 4 ("Instalación de iTRAFFIC en hosting, migración de la base de datos de TRAFFIC y reparametrización acorde a las nuevas funcionalidades"). [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/Propuesta comercial - Migración TRAFFIC a iTRAFFIC - Buenos Aires Educando.docx` y `.pdf`.
- Softur.Serenity: no se consultó.

## Cambios hechos
- Dos celdas de la tabla de Proceso de Implementación (página 4).

## Errores y cómo se resolvieron
- `powershell.exe -Command "& script.ps1"` falla por política de ejecución; correr el armado desde la herramienta PowerShell (pwsh) y el render con `powershell.exe -ExecutionPolicy Bypass -File`. [datos]

## Riesgos
- Ubicación de la reparametrización por confirmar (etapa 4 o en otro lado). [hipótesis]

## Pendientes
- [ ] Confirmar ubicación de la reparametrización — usuaria.
- [ ] Confirmar quién provee el hosting y si el abono de USD 300 lo incluye — usuaria.

## Cómo validar
Abrir el PDF, página 4: etapa 4 con reparametrización, etapa 5 sin ella.

## Datos que pueden quedar viejos
- Setup USD 1.200, soporte USD 300, sin IVA — (foto al 2026-12-18)
