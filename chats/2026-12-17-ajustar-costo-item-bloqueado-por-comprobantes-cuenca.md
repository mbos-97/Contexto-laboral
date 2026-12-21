# Ajustar costo de un ítem bloqueado por comprobantes (Cuenca del Plata, IOZ120)

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Cuenca del Plata — iTRAFFIC
- **Actualiza a:** No aplica. Relacionado con [2026-11-30-ajuste-costo-negativo-cuenca.md](2026-11-30-ajuste-costo-negativo-cuenca.md)

## Objetivo
Ajustar el costo de un ítem de la reserva IOZ120 sin desactivar la validación que impide modificar ítems con comprobantes cargados.

## Estado final
Respondido desde el código. La pestaña de Chrome de la usuaria no era visible para la sesión: no se vio la reserva ni el mensaje exacto.

## Decisiones y por qué
- El bloqueo del ítem lo arma el SP `iReserva_Permisos` (lo llama `ReservaService.Permisos` al abrir el ítem). Con `MODIFRVAXREGLA = .T.` deja `Modificar = 0` si el ítem tiene factura de venta (`fac_det`), imputación en AUT del operador del ítem (`imputaci`/`autoriza`, salvo `AUTOFROMRULES`) u OP del operador sin saldo pendiente (`mov_ord`/`ordenpag`, salvo `CONFIGSMSV`). `[código]`
- Excepciones que ya trae el SP (no hay que quitar la validación) `[código]`:
  - Ítem cuya descripción contiene "ajuste": siempre modificable/borrable. Los ítems nuevos tampoco se validan.
  - Usuario con rol listado en `parame` `UADM`: modifica igual.
  - `parame` `ABRE` con `descrip = 'det_rva'` y `paramexml` empezando con el `iddet_rva`: abre ese ítem puntual.
  - OP con saldo pendiente con el operador (`fsp_SaldoReservaOperXMonedaCosto` ≠ 0): deja modificar.
  - `LMODIFCONFAC = .T.`: si sólo hay factura de venta (sin AUT ni OP), deja modificar.
  - `VALIDABLOQAUT = .T.` + rol en `parame` `BLQA`: deja modificar si el bloqueo es por AUT.
- Camino recomendado: **Ajuste de Costos** desde la reserva (ítems del operador → costo a llegar nuevo) → crea un eventual "AJUSTE DE COSTO - operador" por la diferencia, sin tocar el ítem bloqueado.
- Ojo: `RVAFACTURADANOMODIF`, `RVASALDADANOMODIF` y `MODIFRVAFECOUT` se evalúan al final y bloquean incluso las excepciones (salvo roles `RVAF` / `RVAS` / `modificarvafecout`). `[código]`
- Aparte existen bloqueos de campo en el ítem: `BLOQUEARCOSTOALLEGAR_EN_FACTURAPROV` (costo a llegar si el operador tiene factura de proveedor en la reserva) y `BLOQUEARVALORALLEGAR_EN_ITEMFACTURADO`. `[código]`

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iReserva_Permisos.sql`
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaService.cs` (`Permisos`, ~l. 801)
- `Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEditorDialog.ts` (~l. 1811 aplica permisos y `EDIT_DETRVA_PERMISOS`; ~l. 4675 `validarBloqueosPorFacturacion`)
- `Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEndpoint.generated.cs` (`ValidarBloqueoValorALlegar`, `ValidarBloqueoCostoALlegar`)
- Tablas: `det_rva`, `fac_det`, `factura`, `imputaci`, `autoriza`, `mov_ord`, `ordenpag`, `fac_prov`, `fac_ing`, `parame` (UADM, ABRE, BLQA, RVAF, RVAS), `config`

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con ítems de distintos operadores el Ajuste de Costos deja operador vacío: hacerlo por operador.

## Pendientes
- [ ] Ver en IOZ120 qué comprobante bloquea (factura, AUT u OP) y hacer el Ajuste de Costos — usuaria.

## Cómo validar
Abrir el ítem: si los campos quedan en sólo lectura, el bloqueo es de `iReserva_Permisos`. Hacer Ajuste de Costos y ver el eventual nuevo editable.

## Datos que pueden quedar viejos
Código al 2026-12-17; configs de Cuenca no verificadas.
