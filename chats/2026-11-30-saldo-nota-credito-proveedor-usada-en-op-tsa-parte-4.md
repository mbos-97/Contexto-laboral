# Saldo de NC en Saldos Proveedores: filtrar por "Nro.Comp", no por "Nro_Comp"

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Trips South America (TSA)
- **Actualiza a:** [2026-11-30-saldo-nota-credito-proveedor-usada-en-op-tsa-parte-3.md](2026-11-30-saldo-nota-credito-proveedor-usada-en-op-tsa-parte-3.md)

## Objetivo
La usuaria filtró por la NC y veía sólo la línea de la NC, sin las OP que la usaron.

## Estado final
Terminado: causa identificada y verificada; correo corregido.

## Decisiones y por qué
- La grilla tiene dos columnas parecidas: **Nro.Comp** (campo `NroComp`) y **Nro_Comp** (campo `Nro_comp`). En las líneas de uso de la NC (Origen 3), `Nro_comp` = número de la OP y `NroComp` = número de la NC. Filtrando por Nro_Comp sale sólo la NC; por **Nro.Comp** salen la NC y las OP. [datos]
- El rango de Fecha Comprob filtra por la fecha de cada OP: con 01/09/2026–30/11/2026 queda afuera la OP 0099004154 (27/08/2026). Hay que arrancar antes de la primera OP. [datos]

## Archivos, tablas y objetos relevantes
Softur.Serenity: `Softur.Serene.Web/Modules/Z_Reportes/SaldoProveedor_List/SaldoProveedor_ListColumns.cs` (columnas `NroComp` / `Nro_comp`). SP `iLSALDPRO_ListItraffic`.

## Cambios hechos
Ninguno en TSA.

## Errores y cómo se resolvieron
- Filtro sobre Nro_Comp — devuelve sólo la NC — usar Nro.Comp.
- Rango desde 01/09 — falta una OP — usar desde una fecha anterior a la primera OP.

## Riesgos
Las dos columnas se llaman casi igual; conviene remarcarlo en todo instructivo.

## Pendientes
- [ ] Enviar el correo corregido a TSA — usuaria.

## Cómo validar
Origen 3, Moneda P, Fecha Comprob 01/01/2026–30/11/2026, Editar filtro Nro.Comp contiene 000900000523 → 4 líneas (NC + OP 4154, 4155, 4156).

## Datos que pueden quedar viejos
- Usos de la NC 000900000523: OP 4154 (27/08), 4155 (03/09), 4156 (18/09) — (foto al 2026-11-30)
