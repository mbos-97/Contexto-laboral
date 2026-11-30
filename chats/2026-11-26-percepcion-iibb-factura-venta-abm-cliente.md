# Percepción IIBB en facturas de venta: se configura en el ABM de cliente

**Fecha:** 2026-11-26
**Estado:** Terminado (respuesta rápida; no se probó en una base). `git pull` falló (sin acceso a tfs.softur.com.ar): se leyó la copia local.

## Hallazgos
- Sí, se configura en el ABM de cliente (`Agencia`), detalle `AgenciaIB` (solapa IIBB): Nº inscripción, condición IB (`Ib_cond`, tabla `parame` CIBR), coeficiente CM05, agente de retención, riesgo y **concepto** (`Ib_concepto`). [código]
- El concepto apunta a `tiporet` (Tipos de retención/percepción), que tiene el **porcentaje** y el importe mínimo. [código]
- Al generar la factura desde la reserva, el SP calcula `Factura.Percepcionib` = base × porcentaje del concepto del cliente y lo suma al total. Base: gravado (+ exento y no gravado según `LPERCSOBREGRAV`); sólo en pesos. [código]
- Configs que lo condicionan: `PERCEPIBSOLOSINLEGAJO` (sólo clientes sin legajo), `PERCEPCONMARCARVA` (sólo si la reserva tiene tipo contribuyente 'P' y el cliente es RI/RS), `PERCEPCUEN`, `VALIDAIMPORTEMIN` (anula si no supera el mínimo del concepto). [código]
- Carga masiva: `IImport_PadronIB` importa el padrón ARBA, crea `AgenciaIB` y conceptos `IA..` en `tiporet` según alícuota; CF queda en 0. [código]
- Otras percepciones (RG 4815/5672 Ganancias, RG 5235/5272) son listados/columnas aparte, no este campo. [código]

## Softur.Serenity consultado
- `Softur.Serene.Model/Modules/*/Entities/AgenciaibRow.generated.cs`, `AgenciaRow.generated.cs`, `F_Clientes/Entities/FacturaRow.generated.cs`.
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iReserva_FacturaCreateUpdatexIdxMoneda.sql` (bloque "Calculo percepcionIIBB"), `IImport_PadronIB.sql`.
- Tablas: `Agencia`, `AgenciaIB`, `tiporet`, `Factura`, `config`.
