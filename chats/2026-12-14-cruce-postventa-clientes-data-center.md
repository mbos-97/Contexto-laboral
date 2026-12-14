# Cruce de clientes de Postventa con la lista del data center

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur — Postventa / infraestructura
- **Actualiza a:** No aplica

## Objetivo
Comparar los clientes de la planilla de Postventa (10/12) con un mensaje que lista los clientes alojados en el data center Tuaiti (Salta), el servidor compartido y los que se cubren fuera del data center; marcar en amarillo los que no coinciden.

## Estado final
Terminado. Copia marcada en `Entregables/Postventa_20261210_cruce_data_center.xlsx`:
- Hoja "Postventa": celda del cliente (columna A) en amarillo si no figura en el mensaje.
- Hoja "Cruce mensaje": cada cliente del mensaje con su equivalente en el Excel; en amarillo los que no están.

## Decisiones y por qué
- Se marcó sólo la columna A, no la fila entera: la columna A parece ordenada por separado del resto (el encabezado "Empresa" quedó en la fila 35 y hay comentarios que no corresponden al cliente de la fila). [datos]
- Coincidencias probables a confirmar: privilegedba ↔ PRIVILEG, "Sí, Viajo (SRI)" ↔ SRI TOUR, Estropical ↔ TROPICAL. [hipótesis]

## Archivos, tablas y objetos relevantes
- Origen: `Postventa_20261210.xlsx` (Descargas). No se consultó Softur.Serenity.

## Cambios hechos
Se generó la copia marcada; el original no se tocó.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si la columna A está desalineada, el resto de los datos por fila (categoría, contacto, comentarios) no corresponde al cliente.

## Pendientes
- [ ] Confirmar las 3 coincidencias probables — usuaria.
- [ ] Revisar el orden de la columna A de la planilla de Postventa — usuaria.

## Cómo validar
Abrir la copia y revisar las celdas amarillas y la hoja "Cruce mensaje".

## Datos que pueden quedar viejos
- Excel: 123 clientes, 54 coinciden, 69 no — (foto al 2026-12-14)
- Mensaje: 62 entradas, 8 sin equivalente en el Excel (Adora Mendoza, Calafate Tours, Esbitur, Excellent, Southern Spirit, dot, elcamino, ushuaiaelite) — (foto al 2026-12-14)
