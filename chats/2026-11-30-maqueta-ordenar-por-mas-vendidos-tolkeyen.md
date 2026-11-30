# Maqueta Tolkeyen: opción "Más vendidos" en "Ordenar por"

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Tolkeyen Patagonia — buscador web de servicios
- **Actualiza a:** Relacionada con [etiqueta Servicio a requerir](2026-11-30-maqueta-leyenda-servicio-a-requerir-tolkeyen-parte-2.md)

## Objetivo
Mostrar el desplegable "Ordenar por" con una nueva opción "Más vendidos".

## Estado final
Terminado.

## Decisiones y por qué
- "Más vendidos" va primera en la lista, arriba de Nombre A-Z / Z-A y Precio. Lo eligió la IA porque el pedido no decía dónde ponerla. [hipótesis]
- Mismo gris, tamaño y alineación que el resto de las opciones; se usó Arial porque Roboto no está instalada. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/Ordenar_por_Mas_vendidos.png`

## Cambios hechos
- Se agregó una fila al desplegable y se bajaron 32 px las opciones existentes, incluida la seleccionada.

## Errores y cómo se resolvieron
- En PowerShell `R` es alias de Invoke-History y las variables no distinguen mayúsculas (`$mx` = `$Mx`): se renombraron la función y las variables.

## Riesgos
No aplica.

## Pendientes
No aplica.

## Cómo validar
Abrir el PNG: 5 opciones alineadas y bordes del desplegable completos.

## Datos que pueden quedar viejos
No aplica.
