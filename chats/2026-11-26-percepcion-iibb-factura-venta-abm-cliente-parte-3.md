# Percepción IIBB — Cuenca IOW797: la empresa que percibe es Duran Vaca (parte 3)

**Fecha:** 2026-11-26
**Estado:** Aclarado. Sin cambios en la base.

## Hallazgos
- La usuaria aclara que la empresa que debe reflejar la percepción es Duran Vaca, no Transporte Cuenca del Plata. [decisión]
- En Cuenca, Procedencia (`parame` TIOC): `F` = Forest, `P` = Patricia Duran Vaca, `T` = Transporte Cuenca del Plata. La "P" que exige `PERCEPCONMARCARVA` es Duran Vaca. [datos]
- Solución: cambiar la Procedencia de la IOW797 de T a P y volver a generar la factura; la percepción (3,31%) se calcula sólo en la factura en pesos. [código] (no probado)

## Softur.Serenity consultado
- Lo mismo que la parte 2 (`ReservaRow.generated.cs`, `iReserva_FacturaCreateUpdatexIdxMoneda.sql`).
