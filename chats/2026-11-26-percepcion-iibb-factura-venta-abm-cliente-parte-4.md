# Percepción IIBB — Cuenca IOW797: el cambio no quedó grabado (parte 4)

**Fecha:** 2026-11-26
**Estado:** Diagnosticado (sólo lectura). Sin cambios en la base.

## Hallazgos
- La usuaria dice que ya cambiaron la reserva y sigue sin percepción. En la base la IOW797 (id 604641) sigue con Procedencia `T` (Transporte Cuenca del Plata) y Empresa `IdEmpresa` = 2 (Transporte Cuenca del Plata S.A.S.). [datos]
- Las 3 facturas pre-generadas siguen siendo las del 21/11 18:56 (ids 1680382/83/84, nro 0, percepción 0): no se regeneraron. [datos]
- La reserva tiene dos campos distintos: **Empresa** (`IdEmpresa`, tabla `Empresa`: 1 Duran Vaca, 2 Transporte Cuenca, 3 Forest) y **Procedencia** (`Tipocont`, `parame` TIOC: P/T/F). El SP de percepción mira la **Procedencia**, no la Empresa. [código + datos]

## Softur.Serenity consultado
- `E_Ventas/Entities/ReservaRow.generated.cs` (IdEmpresa, Tipocont), `L_Configuraciones/Entities/EmpresaRow`.
