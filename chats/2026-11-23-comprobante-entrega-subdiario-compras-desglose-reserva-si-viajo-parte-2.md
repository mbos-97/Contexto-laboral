# Comprobante de entrega Si, viajo: ajustes de texto

- **Fecha:** 2026-11-23
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Si, viajo
- **Actualiza a:** [2026-11-23-comprobante-entrega-subdiario-compras-desglose-reserva-si-viajo.md](2026-11-23-comprobante-entrega-subdiario-compras-desglose-reserva-si-viajo.md)

## Objetivo
Ajustar el comprobante según lo pedido por la usuaria.

## Estado final
Terminado. Documento de 3 páginas (.docx y .pdf), sobre los mismos archivos.

## Decisiones y por qué
- En el paso 2 el reporte se nombra sin errores de tipeo ("Factura mensual con detalle IMPUTACION"): la usuaria ya los conoce y no quiere mostrarlos en el comprobante. Las capturas quedan como están. `[decisión]`
- En "A tener en cuenta": los gastos (GAS) no tienen reservas asociadas, pero muestran el número de cuenta al que está asociado cada gasto. `[decisión]`
- Se quitó el ítem sobre el filtro Fecha Comp y el límite de 100 registros. `[decisión]`

## Archivos, tablas y objetos relevantes
- `Entregables/Comprobante de entrega - Subdiario de compras con desglose por reserva - Si, viajo (marca Softur).docx` y `.pdf`.

## Cambios hechos
- Se regeneraron el .docx y el .pdf. Sin cambios en iTRAFFIC ni en Softur.Serenity.

## Errores y cómo se resolvieron
- No aplica.

## Riesgos
- Siguen abiertos el nombre del reporte y el filtro de fecha de reserva, que no se aplica (ver la memoria anterior). `[código]`

## Pendientes
- No aplica (los pendientes siguen en la memoria anterior).

## Cómo validar
1. Página 2, paso 2: "Factura mensual con detalle IMPUTACION". Página 3, sección 03: tres ítems, el de gastos con el número de cuenta.

## Datos que pueden quedar viejos
- No aplica.
