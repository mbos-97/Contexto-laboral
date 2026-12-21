# AUT automática: error "El Total local no coincide con el desglosado" al guardarla

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Pablo Arenas (instancia `iTraffic_PabloArenas`)
- **Actualiza a:** [2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-4.md](2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-4.md)

## Objetivo
La usuaria abre la AUT 6 (DI0004) y al guardar sale "El Total local no coincide con el desglosado. Desglosado: 0, Total:NaN".

## Estado final
Diagnóstico hecho. Sin cambios en iTRAFFIC ni en código.

## Decisiones y por qué
- Validación en `Modules/G_Proveedores/Autoriza/AutorizaDialog.ts` `validateBeforeSave` (~línea 129): compara `Imp_dolar`, `Imp_local`, `Imp_pesos` de la AUT contra la suma de las líneas de `Imputaci`. `[código]`
- AUT 6: `Imp_local` e `Imp_pesos` en **NULL** (no vienen en el Retrieve); la AUT 5, cargada a mano, los tiene en 0. Las líneas de imputación de la 6 tienen Imp_local = 0. NULL en pantalla = NaN → no coincide. `[datos]`
- Causa en código: `iAutoriza_GeneratFromDet_rvapayment.sql`, el `insert into autoriza` no informa `Imp_local` ni `Imp_pesos` (sí `Imp_dolar`, `Imp_retenc`, `Retsobrefac`). `[código]`
- La línea "PESOS [P]: 44.364242 | DOLARES [D]: 1" de la pantalla la arma el helper de moneda al abrir (`comphelper.updateMoneda` → editor `ComprobCambio`), no prueba que exista `comprobcambio` en la base (la 6 sigue con 0 filas). `[código]` `[datos]`
- Posible destrabe en pantalla: editar el Importe de la línea (volver a escribir 10 y salir de la celda) dispara `updateParentTotals` (`ImputaciAutorizaEditor.ts` ~384) y deja los totales en 0; ahí el guardado pasaría la validación y, al guardar, se mandaría el `ComprobCambio` armado en pantalla. Puede frenarlo el control "importe mayor al saldo" si el saldo de la línea da menos de 10. `[hipótesis]`

## Archivos, tablas y objetos relevantes
- `AutorizaDialog.ts`, `AutorizaForm.generated.cs` (Totales: Imp_pesos, Imp_dolar, Imp_local ReadOnly), `ImputaciAutorizaEditor.ts`, `iAutoriza_GeneratFromDet_rvapayment.sql`.

## Cambios hechos
- Ninguno.

## Riesgos
- Toda AUT automática nueva va a tener el mismo problema (no se puede guardar a mano y no sale en Saldo Autoriza) hasta corregir el SP.

## Pendientes
- [ ] Desarrollo: en `iAutoriza_GeneratFromDet_rvapayment` grabar `Imp_local = 0` e `Imp_pesos = 0` en el insert de `autoriza`, revisar por qué no queda `comprobcambio`, y corregir las AUT ya generadas.
- [ ] Usuaria: probar el destrabe (reescribir el importe de la línea y guardar) y avisar.

## Cómo validar
1. Tras guardar la AUT 6: Retrieve con Imp_local/Imp_pesos = 0 y `Comprobcambio` List con Idcomprob 6; aparece en Saldo Autoriza 21/12/2026.

## Datos que pueden quedar viejos
- Estado de la AUT 6 — (foto al 2026-12-21)
