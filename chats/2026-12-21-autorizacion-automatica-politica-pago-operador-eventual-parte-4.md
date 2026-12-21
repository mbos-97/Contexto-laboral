# AUT automática de DI0004 (Pablo Arenas) no aparece en Saldo Autoriza

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Pablo Arenas (instancia `iTraffic_PabloArenas`)
- **Actualiza a:** [2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-3.md](2026-12-21-autorizacion-automatica-politica-pago-operador-eventual-parte-3.md)

## Objetivo
Con el operador corregido se generó la AUT; ver por qué no sale en Reportes › Saldo Autoriza (`Z_Reportes/SaldoAutoriza_List`).

## Estado final
Diagnóstico hecho, sin corregir. Sólo lectura (servicios List/Retrieve desde Chrome); no se guardó nada.

## Decisiones y por qué
- AUT #6: WELCOMEBEDS 254, 21/12/2026, USD 10 (cambio 44.364242), imputada a DI0004 por 10, `Idreservapayment` = 27388. `[datos]`
- **No tiene registros en `comprobcambio` (cod_comp AUT)**; las AUT 1 a 5 sí. El SP del reporte `iLSALDAUTORIZA_ListItraffic` necesita ese cambio: con origen "según comprobantes" (tipocc 2/5) hace INNER JOIN a `comprobcambio` por moneda; con "previstos" (tipocc 1/4) LEFT JOIN, pero importe = `imputaci.Importe * cc.cambio` queda NULL. Probado contra el servicio del reporte con todas las combinaciones de origen y moneda, rango 2024–2027: salen AUT 1, 4, 5 y nunca la 6. `[datos]` `[código]`
- AUT 2 y 3 tampoco salen, por otro motivo: sus operadores (15 y 17) ya no existen (INNER JOIN `operador`). `[datos]` `[código]`
- Por código el generador (`iAutoriza_GeneratFromDet_rvapayment`) llama a `iInsertComprobcambio_MonedaComp 'AUT'` → `iInsertComprobcambio_Seguncambiocomprob`, que siempre inserta (moneda→misma, D→P, y monedas de `parame` MONE). No se pudo ver por qué falta en la base: puede ser una versión distinta del SP en el servidor o que algo lo haya borrado después. `[hipótesis]`
- El filtro `idReserva` del servicio del reporte no filtra en tipocc 1 (devuelve las mismas AUT). `[datos]`

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Web/Modules/Z_Reportes/SaldoAutoriza_List/*` (request: cod_oper, fec_Compdesde/Hasta, tipocc, tiposaldo, moneda, estadoRva…).
- `ScriptsBD/Sp/iLSALDAUTORIZA_ListItraffic.sql` (ramas tipocc 2/5 línea ~130, 1/4 línea ~334; filtro final `a.Fecha between fec_comp`).
- `ScriptsBD/Sp/iInsertComprobcambio_Seguncambiocomprob.sql`.
- Pantalla de AUT: `AutorizaForm` tiene `ComprobCambio` (oculto) y al guardar corre `Autoriza_AfterSave`.

## Cambios hechos
- Ninguno.

## Riesgos
- Si falta el SP actualizado en el servidor del cliente, toda AUT automática nueva va a quedar fuera del reporte.

## Pendientes
- [ ] Usuaria: volver a guardar la DI0004 (el generador borra y regenera el cambio de la AUT existente) y revisar si aparece; si no, pedir a desarrollo revisar `comprobcambio` de la AUT 6 y la versión de `iAutoriza_GeneratFromDet_rvapayment` / `iInsertComprobcambio_Seguncambiocomprob` en la base del cliente.

## Cómo validar
1. Servicio `Services/H_Contabilidad/Comprobcambio/List` con Cod_comp = AUT: deben aparecer filas con Idcomprob 6 (D→D y D→P).
2. Saldo Autoriza, Fecha Autorizado 21/12/2026: debe salir la AUT 6 de DI0004.

## Datos que pueden quedar viejos
- AUT y cotizaciones de la base de Pablo Arenas — (foto al 2026-12-21)
