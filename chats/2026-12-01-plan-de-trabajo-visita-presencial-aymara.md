# Plan de trabajo — visita presencial de implementación a Aymara (3 días)

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Aymara — implementación iTRAFFIC receptivo
- **Actualiza a:** basado en [2026-11-16-circuito-sugerido-empresas-receptivas-parte-5.md](2026-11-16-circuito-sugerido-empresas-receptivas-parte-5.md)

## Objetivo
Armar, a partir del "Circuito sugerido para empresas receptivas", el plan de trabajo de una visita presencial de 3 días a Aymara, segmentado por horas, con tareas y objetivos por día.

## Estado final
Terminado. `Trabajo/Entregables/Plan de trabajo - Visita presencial - Aymara (marca Softur).docx` (+ `.pdf`), 4 páginas.

## Decisiones y por qué
- Visita: martes 15, miércoles 16 y jueves 17/12/2026; implementadora de Softur: Sofía; sectores: Ventas, Operaciones y Administración. `[decisión]`
- Alcance pedido: ficha operativa; carga de todos los vehículos y choferes; plannings; asignación de guías, operadores, móviles y conductores; órdenes de servicio; costeo de servicios propios y de terceros desde el recosteo directo del planning; imputación de autorizaciones de pago y facturas contra planning; órdenes de pago contra autorizaciones. `[decisión]`
- Estructura: portada (datos de la visita, objetivo, recuadro "Antes de la visita") + una página por día (recuadro "Objetivo del día" y agenda Horario / Actividad y tareas / Participan, 9:00–17:00 con almuerzo 13–14) + recuadro final "Resultado esperado". Sin "Próximos pasos". `[decisión]` (criterio propio, validar con la usuaria)
- Día 1 maestros + reserva + ficha; Día 2 plannings, recursos y órdenes de servicio (Operaciones); Día 3 costeo, AUT, facturas, OP y controles (Administración), con caso integral de cierre con los tres sectores. `[decisión]` (criterio propio)

## Archivos, tablas y objetos relevantes
Softur.Serenity consultado (sólo lectura, `git pull` previo): `[código]`
- `Softur.Serene.Web/Common/Navigation/NavigationItems.cs` — menús Receptivo › Ficha Operativa / Choferes / Vehículos; Proveedores › Autorización Pagos / Facturas Proveedores / Ordenes de Pago.
- `J_Receptivo/Vehiculo/VehiculoForm.generated.cs` — código, capacidad, descripción, modelo, tipo, es propio, proveedor, vigencia; categoría "Datos Manifiesto" (matrícula, seguro, etc.).
- `J_Receptivo/Chofer/ChoferForm.generated.cs` — código, nombre, libreta, cargo (`CAVE`), teléfono, fecha de nacimiento.
- `J_Receptivo/Bloqueo/BloqueoForm.cs` — planning: vehículo, chofer, prestador, fecha/horas, estado, servicio de costo, moneda, costo total, adicionales, base pax.
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iFichaopern_BloqueoAfterSave.sql` — bloque `@estadobloqueo='R'` (recosteo directo: reparte el costo del planning entre los ítems por pax).
- `J_Receptivo/FichaOperativa/FichaOperativaGrid.ts` — impresión `FICHAOPE` (órdenes de servicio), Pedidos, agregar/quitar planning, desdobles, cerrar ficha.

## Cambios hechos
- Se creó el .docx y el .pdf del plan sobre el paquete Word de marca Softur del circuito sugerido (generador en scratchpad, no persiste: `gen_aymara.ps1`).

## Errores y cómo se resolvieron
- Funciones de PowerShell llamadas `R`, `H`, `CP` chocaban con alias (`r`, `h`, `cp`) — se renombraron.

## Riesgos
- "?nro de planning" al imputar factura de proveedor y si la OP exige la AUT autorizada siguen sin probarse en pantalla; conviene que la implementadora lo pruebe antes de la visita. `[hipótesis]`
- No hay datos previos de Aymara en la memoria (flota, cantidad de usuarios, si usan desdobles); la agenda es estándar. `[hipótesis]`

## Pendientes
- [ ] Validar el plan con la usuaria / Sofía y con Aymara.
- [ ] Probar "?nro de planning" en facturas de proveedor antes del 15/12 — implementación.

## Cómo validar
1. PDF de 4 páginas: portada con datos de la visita y "Antes de la visita"; una página por día con agenda horaria; recuadro "Resultado esperado" al final.

## Datos que pueden quedar viejos
- Fechas de la visita — 15 al 17/12/2026 — (foto al 2026-12-01)
