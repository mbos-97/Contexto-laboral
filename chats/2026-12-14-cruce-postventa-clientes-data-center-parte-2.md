# Cruce Postventa vs data center — hoja CLIENTES NO TUAITI

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur — Postventa / infraestructura
- **Actualiza a:** [chats/2026-12-14-cruce-postventa-clientes-data-center.md](2026-12-14-cruce-postventa-clientes-data-center.md)

## Objetivo
Pasar a una segunda hoja, "CLIENTES NO TUAITI", los clientes del Excel que no figuran en el mensaje del data center.

## Estado final
Terminado. `Entregables/Postventa_20261210_cruce_data_center.xlsx` queda con: "Postventa" (54 clientes Tuaiti), "CLIENTES NO TUAITI" (69, nombre en amarillo) y "Cruce mensaje".

## Decisiones y por qué
- Las filas se movieron (se borran de Postventa), con las columnas B:L tal como estaban. [decisión]
- La selección se hizo por nombre, no por color: el original ya traía 19 celdas amarillas propias (entre ellas Wanderlust, que sí es Tuaiti). En Postventa se quitó ese amarillo. [datos]
- Aerolíneas Argentinas estaba en A1, en lugar del encabezado: pasa sin datos en B:L, y la fila suelta "Empresa" (con datos de algún cliente) quedó en Postventa. [datos]

## Archivos, tablas y objetos relevantes
- Origen: `Postventa_20261210.xlsx` (Descargas). No se consultó Softur.Serenity.

## Cambios hechos
Se rearmó la copia en Entregables desde el original.

## Errores y cómo se resolvieron
- Mover por color arrastró a Wanderlust y perdió las dos filas de Vivencias — el original ya tenía amarillos — se rehizo por nombre.
- Excel COM en PS 5.1: asignar `Cells.Item(r,c).Value2 = <double>` tira InvalidCast — usar `Range.Copy(destino)`.
- Abrir con COM un archivo dentro de OneDrive falla a veces — trabajar en el scratchpad y copiar al final.

## Riesgos
- La columna A sigue desalineada respecto de B:L (heredado del original).

## Pendientes
- [ ] Confirmar coincidencias probables (privilegedba, Sí Viajo/SRI, Estropical) — usuaria.

## Cómo validar
Abrir el archivo: Postventa 54 clientes + fila "Empresa" suelta; CLIENTES NO TUAITI 69.

## Datos que pueden quedar viejos
- 54 Tuaiti / 69 no Tuaiti — (foto al 2026-12-14)
