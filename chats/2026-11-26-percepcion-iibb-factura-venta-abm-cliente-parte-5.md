# Percepción IIBB — Cuenca IOW797: falta "Razón Social a Facturar" (parte 5)

**Fecha:** 2026-11-26
**Estado:** Diagnosticado (sólo lectura). Pendiente confirmación de la usuaria para cambiar el campo y regenerar.

## Hallazgos
- Cambiaron la **Empresa** a Duran Vaca (`IdEmpresa` = 1) y se regeneraron las facturas (26/11 10:59, ids 1683277/78/79), pero siguen con percepción 0. [datos]
- En Cuenca la **Procedencia** (`Tipocont`) se muestra como **"Razón Social a Facturar"**, en la solapa **Mas Datos** de la reserva; sigue en `T` Transporte Cuenca del Plata. Es el campo que mira el SP con `PERCEPCONMARCARVA`. [datos + código]
- Para que perciba: Razón Social a Facturar = Patricia Duran Vaca [P], guardar y regenerar la factura. [hipótesis: no probado]

## Softur.Serenity consultado
- `E_Ventas/Entities/ReservaRow.generated.cs` (Tipocont); formulario de reserva en la UI de Cuenca (solapa Mas Datos).
