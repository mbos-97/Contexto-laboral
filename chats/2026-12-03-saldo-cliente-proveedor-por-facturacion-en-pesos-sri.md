# Saldo cliente y saldo proveedor según facturación, en $, por período (SRI Tour)

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** SRI Tour
- **Actualiza a:** No aplica (complementa [2026-10-28-filtros-saldo-por-moneda-producto.md](2026-10-28-filtros-saldo-por-moneda-producto.md))

## Objetivo
Paso a paso para pegar por correo: saldo de clientes con la deuda según lo facturado, en $, para un período; y el equivalente de proveedores.

## Estado final
Los dos textos se entregaron en el chat, armados desde el código. No se probaron en el iTRAFFIC de SRI: no se llegó a ver ese entorno (en Chrome la pestaña a la vista era la ficha de SRI en el CRM). `[código]`

## Decisiones y por qué
- Origen = "Comprobantes" (`tipocc` 2) en los dos reportes: toma facturas, N/C, recibos u OP, no lo previsto de la reserva. `[código]`
- Período = **Fecha Comprob**: filtra por igual facturas y cobros/pagos, así que el resultado es el saldo de los movimientos del período. Para el saldo acumulado a una fecha, "desde" va antes del primer comprobante. `[código]`
- Moneda del listado = $: en cliente vacía equivale a $; en proveedor vacía equivale a **USD**, hay que elegirla. `[código]`
- El otro filtro de moneda va vacío para incluir todo convertido a $. En cliente filtra por moneda de la reserva; en proveedor, por moneda del comprobante. `[código]`
- TipoSaldo = CON SALDO deja sólo lo pendiente. `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/Z_Reportes/SaldoCliente_List` y `SaldoProveedor_List` (Grid.ts, Columns.cs); SP `iLSALDRVA_ListItraffic.sql` e `iLSALDPRO_ListItraffic.sql`; `ParameDefault.sql` (`TSPC`, `TSDO`); `App_Data/texts/user.texts.invariant.json` (nombres de filtros).
- Config que cambia el resultado: `LFILTRAFEFCHACARGA = .T.` (proveedor: usa fecha de carga en vez de fecha de factura), `RECIBOSOLOFACTURADO` (cliente: quita reservas sin factura en el período).

## Cambios hechos
Ninguno en sistemas.

## Errores y cómo se resolvieron
- Se intentó probar direcciones posibles de SRI y el permiso fue denegado — no se insistió. La ficha del CRM no tiene el sitio web cargado.

## Riesgos
- Los nombres de menú y filtros se pueden traducir por cliente; en SRI pueden figurar distinto. `[hipótesis]`
- Los recibos a cuenta sin factura también aparecen y restan en "Comprobantes". `[código]`

## Pendientes
- [ ] Confirmar nombres de menú y filtros en el iTRAFFIC de SRI antes de enviar — usuaria.

## Cómo validar
Correr cada reporte para un cliente y un proveedor conocidos y comparar con sus facturas y recibos / OP del período.

## Datos que pueden quedar viejos
- Valores por defecto de los filtros según el código al 2026-12-03.
