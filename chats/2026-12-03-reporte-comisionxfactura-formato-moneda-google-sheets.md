# Reporte COMISIONXFACTURA1: formato moneda en Google Sheets

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** cliente que usa el reporte COMISIONXFACTURA1 (no identificado en la tarea)
- **Actualiza a:** No aplica

## Objetivo
Entender por qué el cliente dice que, al subir a Google Sheets el Excel exportado y dar formato moneda, los valores "se disparan" por comas y puntos.

## Estado final
Parcial: el Excel exportado está bien y el problema no se ve en la planilla revisada. Falta una captura del cliente para identificar su caso.

## Decisiones y por qué
- No se atribuye el problema a la exportación: todas las columnas de importes son numéricas, con formato General y sin separadores guardados. [datos]
- En la planilla de Google, las columnas Total Facturado, VentaSinIVA y Utilidad ya tienen formato moneda y conservan el mismo valor que el Excel. [datos]
- Posible lectura errónea: 237000 pasa a verse $237.000,00 (se agregan miles y dos decimales). [hipótesis]

## Archivos, tablas y objetos relevantes
- `Downloads/Softur.Serene.Reports.DinamicReportFomDb_20261201_1602.xlsx` (generado con GemBox.Spreadsheet) y su copia en Google Sheets, pestaña única Sheet1.
- Softur.Serenity: no se consultó.

## Cambios hechos
Ninguno en el archivo ni en la planilla.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si el cliente copia y pega o importa como texto/CSV, la configuración regional sí puede cambiar la lectura de puntos y comas. [hipótesis]

## Pendientes
- [ ] Pedir al cliente captura antes/después de una celda, con la barra de fórmulas visible — usuaria.
- [ ] Columna Comisión: 14 de 15 facturas con servicios excluidos calculan el 1% sobre Total Facturado y sólo AG6837 sobre Subtotal; DI8501 muestra 700 y no 3.900. Sin revisar en código. [datos]

## Cómo validar
Pararse en una celda con formato moneda y comparar el valor de la barra de fórmulas con el Excel original.

## Datos que pueden quedar viejos
- 26 facturas; venta sin IVA 8.013.250, costo 7.115.750, utilidad 897.500 — (foto al 2026-12-03)
