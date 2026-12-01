# Plan de trabajo visita Aymara — ajustes de la usuaria (sin horarios, días reordenados)

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Aymara — implementación iTRAFFIC receptivo
- **Actualiza a:** [2026-12-01-plan-de-trabajo-visita-presencial-aymara.md](2026-12-01-plan-de-trabajo-visita-presencial-aymara.md)

## Objetivo
Aplicar las correcciones de la usuaria al plan de la visita (15 al 17/12).

## Estado final
Terminado. `Entregables/Plan de trabajo - Visita presencial - Aymara (marca Softur).docx` (+ `.pdf`) reemplazados, 4 páginas.

## Decisiones y por qué
- "Antes de la visita": sólo usuarios/permisos y la planilla de vehículos y choferes. Se quitan listar guías/operadores/tarifas, cargar reservas de los días de la visita y la sala con proyector. `[decisión]`
- Sin horarios por tarea: la columna pasa a "Momento" (Mañana / Tarde, sólo en la primera fila de cada bloque) y se quita el almuerzo. `[decisión]` (Mañana/Tarde es criterio propio, basado en "por la tarde ya iniciaría con los plannings")
- Día 1 = toda la carga (vehículos, choferes, reserva, ficha operativa); se quita el bloque "Operadores, prestadores y guías" (cuentas, prestador ↔ operador, tarifas de costo); por la tarde, plannings del día siguiente. `[decisión]`
- Día 2 = carga de plannings + órdenes de servicio + circuito administrativo (recosteo directo, AUT, facturas, OP). `[decisión]`
- Día 3 = repaso (operativo, administrativo, controles) y cierre (caso integral, pendientes). `[decisión]`
- "Resultado esperado": "Vehículos y choferes cargados" (sin guías ni operadores). `[decisión]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity: no se consultó código nuevo.

## Cambios hechos
- Regenerado el .docx/.pdf con el generador del scratchpad (`gen_aymara.ps1`, no persiste).

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Siguen sin probarse "?nro de planning" en facturas de proveedor y si la OP exige la AUT autorizada. `[hipótesis]`

## Pendientes
- [ ] Probar "?nro de planning" en facturas de proveedor antes del 15/12 — implementación.

## Cómo validar
1. PDF de 4 páginas; recuadro "Antes de la visita" con 2 viñetas; agendas sin horas, con Mañana/Tarde; día 3 "Repaso y cierre".

## Datos que pueden quedar viejos
No aplica.
