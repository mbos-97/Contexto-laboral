# iTRAFFIC Mendoza: config MENDOZAPAGOS (columna Pago S/N en la Ficha Operativa)

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Mendoza Viajes (iTRAFFIC_Mendoza)
- **Actualiza a:** No aplica

## Objetivo
Encontrar la config que hace que la columna Pago de la Ficha Operativa muestre S o N según los pagos imputados en el file.

## Estado final
Terminado. La config es **MENDOZAPAGOS**; en Mendoza ya existe con valor `.T.` (terminal TODAS).

## Decisiones y por qué
- Con `MENDOZAPAGOS = .T.`, la columna PAGO de la ficha muestra **S** si la suma de `rec_rva.dolares` (cobros imputados a la reserva) es igual a `reserva.total`, y **N** si es menor. [código]
- Si cobrado > total, o la config está en `.F.`, muestra `servicio.Pago` (dato del maestro de servicios, "Tipodecosteo"). [código]
- Compara importe imputado en dólares (`rec_rva.dolares`) contra el total de la reserva, sin tolerancia: un centavo de diferencia da N. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity, Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/:
  - `iFichaopern_ListItraffic.sql` (declara @MENDOZAPAGOS ~l.4036 y CASE de pago ~l.4501 y ~5100)
  - `iFichaopern_ListItraffic_Dash.sql` (~l.3082)
  - `FichaOperativaxMail.sql` (CASE de pago ~l.4047)
- Softur.Serene.Web/Modules/J_Receptivo/FichaOperativa/FichaOperativaRow.cs (columna "Pago", campo PAGO char(1)).
- Tablas: config, rec_rva, reserva, servicio (campo Pago), camposficha (campo Pago).

## Cambios hechos
Ninguno (solo lectura del código y consulta de la config en iTRAFFIC Mendoza).

## Errores y cómo se resolvieron
- "Ficha" se buscó primero en la ficha de reserva (grilla Det_rva), que no tiene columna Pago — era la Ficha Operativa de Receptivo.

## Riesgos
- Reservas cobradas de más muestran el valor del maestro de servicio, no S.

## Pendientes
No aplica.

## Cómo validar
Abrir la Ficha Operativa en Mendoza con una reserva SALDADO (debe ver S) y otra CON SALDO (debe ver N), con la columna Pago visible en camposficha.

## Datos que pueden quedar viejos
- MENDOZAPAGOS en Mendoza — `.T.`, Idconfig 9978 — (foto al 2026-11-27)
