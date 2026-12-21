# Servicios automáticos / de porcentaje sobre la reserva

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC / Softur.Serenity (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Ubicar en Serenity los "servicios automáticos": servicios con un tipo de servicio específico que calculan su importe sobre los demás ítems de la reserva.

## Estado final
Completo (análisis). Sin cambios en código.

## Decisiones y por qué
- Son dos piezas: (1) qué servicio se agrega solo (configs) y (2) cómo calcula (tipo de servicio con "Porcentaje sobre" y Calcula % Descuento Terrestre/Transporte). `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity (sólo lectura, `git pull` previo): `[código]`
  - Tipo de servicio (`Tip_servForm.generated.cs`, `Tip_servRow`): "Calcula % Descuento Terrrestre" (`Desctierra`), "Calcula % Descuento Transporte" (`Descaereo`), "Porcentaje sobre" (`Id_tipserv` → `parame` código `PORS`, campo `retorno` = base de cálculo). Un servicio es "de porcentaje" si su tipo tiene Desctierra o Descaereo tildado (`ServicioRow.Desctierra/Descaereo` = `jTipServ.*`).
  - Bases (`ScriptsBD/Sp/iCost_Ser_PorcentajeGetDetRva.sql`): BRUT (default; bruto total si ambos tildes, si no bruto aéreo o bruto tierra), NETO/GRAL (neto), CIVA (total con IVA), UTIL (utilidad), GICO (costo total), NOGR (no gravado, topeado al costo), TMCO (comisión agencia). La tarifa del servicio (`cost_ser`: Precio_net, Precio_vta, Iva_adu, Ivav_adu) es el %; vigencia por Fec_desde/hasta y venta (con `COSTOAUTOMATICOXFECCAMBIO` usa la fecha de venta de la reserva).
  - Recalculo: `ReservaService.cs` `ProcesarServiciosAuto` (Presupuesto: `PresupuService.cs` igual). Arma montos de todos los ítems (excluye otros servicios %, ítems cancelados y los de descripción "AJUSTE DE PRECIO" o `IT_DESCRIPEXCLUYEPORC`); con `IT_CALCVENTADETRVASERVAUTO` sólo ítems con `calculaventa`; `IT_NOGRAVADOEV` suma no gravado de eventuales.
  - Alta automática (`ReservaDialog.ts` `RecalcularReserva` / `getServicioAuto`): por cada ítem busca configs con valor = cod_serv: `SERVAUTO` (siempre), `IGASTO`+destino, `IGASOPPR`+oper[/prov], `IGASTOPAIS`+país, `IGASTOAGCIAPAIS`+país agencia, `IGASTOAGCIA`+agencia, `IGASTOTPRV`+tipo rva, `IGASTOTPRO`/`IGASTOTPROADM`+producto. Toma la tarifa vigente en la moneda de la reserva (con `IT_SERVAUTOPRIO`, prioridad de la lista de precios de la agencia). Si queda en 0 lo saca. `RVASERVAUTOONADD` limita cuándo se reprocesa; `SERVAUTO_TR` incluye traslados.

## Cambios hechos
- Ninguno.

## Riesgos
- `TMCO` no está en la lista de tipos válidos (la lista dice `TPCO`), así que se resetea a BRUT: un servicio "% sobre comisión" calcularía sobre el bruto. `[código]` (a confirmar con desarrollo `[hipótesis]`)
- `isServicioAutomatico` reconoce `SERVAUTO` o variables que empiezan con "GAS", pero las reglas son "IGASTO…"/"IGASOPPR…": los servicios agregados por esas reglas no se marcan como automáticos en la pantalla. `[código]` `[hipótesis]` sobre el efecto.

## Pendientes
- [ ] Ninguno.

## Cómo validar
1. Tipo de servicio con tilde Terrestre y Porcentaje sobre = Bruto; servicio con tarifa 5 % y config `SERVAUTO` = cod_serv; cargar un hotel → aparece el servicio con 5 % del bruto terrestre.

## Datos que pueden quedar viejos
- Lógica de pantalla y SP — (foto al 2026-12-21)
