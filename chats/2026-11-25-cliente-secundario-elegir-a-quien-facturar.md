# Cliente secundario: ¿se puede elegir al facturar a quién emitir?

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Cuenca / iTRAFFIC
- **Actualiza a:** [2026-11-04-cliente-secundario-reserva.md](2026-11-04-cliente-secundario-reserva.md)

## Objetivo
Saber si hay algo para activar en Cuenca para que, con cliente principal y secundario cargados en la reserva, al emitir la factura se pueda elegir a cuál de los dos facturar.

## Estado final
Terminado como análisis de código. No se pudo revisar la configuración de Cuenca: el navegador no estaba disponible en la sesión.

## Decisiones y por qué
- No existe un selector "facturar a principal / secundario" al emitir. `iReserva_FacturaCreateUpdatexIdxMoneda` sólo recibe `idreserva`, `moneda`, `letrafact` y `sumacomprob`. [código]
- La decisión la toma la config global `lfacagciados`: con `.T.` y secundario cargado, la factura sale siempre con los datos fiscales del secundario; sin secundario, con los del principal. [código]
- La elección práctica es por reserva: cargar el secundario sólo en las reservas que se facturan a él. Si se quiere facturar al principal, dejar vacío el secundario antes de facturar. [código]
- Alternativa por reserva: `IT_RVA_DATOSFACTURACION = .T.` muestra la categoría "Datos de Facturación" (CUIT, nombre, dirección) en Más Datos; con `LFACCLIRVASECUCUNDARIO = .T.` esos datos pisan los de la factura cuando CUIT y nombre están completos. No cambia condición de IVA ni letra. [código]
- En los dos casos la factura, el recibo y el saldo quedan en el `Cod_agcia` del principal. [código]
- Elegir en el momento de emitir requeriría desarrollo. [hipótesis]

## Archivos, tablas y objetos relevantes
Softur.Serenity, commit `9b6cbd81c4`:
- `ScriptsBD/Sp/iReserva_FacturaCreateUpdatexIdxMoneda.sql` (bloques `lfacagciados` ~l.1500 y `LFACCLIRVASECUCUNDARIO` ~l.1601); mismo patrón en `iReserva_FacturaCreateUpdatexIdxEstadodet_rva`, `IReserva_CreateFacturaFee`, `IReserva_CreateFacturaxCuota`.
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaDialog.ts` (~l.3699, config `IT_RVA_DATOSFACTURACION`).
- `ScriptsBD/DataDefault/ConfigDefault.sql` (`lfacagciados`).
- Tablas: `config`, `reserva.Cod_agcia2`, `reserva.Cuitfacrva`, `Nombrefacrva`, `Direccionfacrva`.

## Cambios hechos
Sólo consulta; no se modificó Softur.Serenity.

## Errores y cómo se resolvieron
- Navegador sin conexión (panel cerrado, extensión de Chrome desconectada) — no se pudo ver Cuenca — queda para revisar.

## Riesgos
- `LFACCLIRVASECUCUNDARIO` no figura en `ConfigDefault.sql`: puede no existir en la base de Cuenca y haya que crearla. [hipótesis]
- Con "Datos de Facturación" la letra y la condición de IVA siguen saliendo del principal (o del secundario): puede emitir una letra incorrecta para ese CUIT. [hipótesis]

## Pendientes
- [ ] Revisar en Cuenca los valores de `lfacagciados`, `LFACCLIRVASECUCUNDARIO` e `IT_RVA_DATOSFACTURACION` — usuaria.

## Cómo validar
En Cuenca (test): reserva con principal y secundario; facturar y ver CUIT y razón social. Repetir sin secundario.

## Datos que pueden quedar viejos
- Valores de config en Cuenca — sin relevar — (foto al 2026-11-25)
