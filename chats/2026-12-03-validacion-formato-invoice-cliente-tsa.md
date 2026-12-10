# Validación del formato INVOICE-CLIENTE y comparación con el invoice actual — TSA

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** TSA (Trips South America), requerimiento 335013 "Desarrollo formato invoice cliente"
- **Actualiza a:** No aplica

## Objetivo
Mostrarle al cliente cómo se vería el formato relevado y de dónde sale cada dato, y comparar el pedido con el invoice actual para decidir si se presupuesta.

## Estado final
Documento terminado, sin enviar. Comparación respondida en el chat: corresponde presupuestar como formato nuevo. La decisión es de la usuaria.

## Decisiones y por qué
- Maqueta con datos ficticios, en inglés y en español, con números por bloque y cada recorte debajo de su tabla. `[decisión]`
- Datos bancarios: se propone la solapa Textgen del cliente, porque admite texto con formato. El campo "Caja Ahorro USD" es de 100 caracteres. `[hipótesis]` (falta validar)
- Ítems de comisión: se plantean con importe positivo, dentro del total y fuera del itinerario. `[hipótesis]` (falta validar)

## Archivos, tablas y objetos relevantes
Softur.Serenity (`git pull` previo, commit `2a1e6a4088`):
- `ScriptsBD/Sp/getReportDataRES4.sql`: datos del informe "Invoice" (`RES4`). Ya tiene `{r_DescripcionIT}` (`det_rvait.descripcion`), `{r_observGral1..4}` (renglones de `reserva.memo`), `{r_direccion_pax}`, `{r_vendedor}`, `{r_cant_pax_cab}`, y `{r_PINVOICELINEA1..13}` (config fija por empresa). No usa `det_rvapayment`. Su `{r_comision}` es `Com_agcia` de la reserva, no una suma por tipo de servicio. `[código]`
- `ScriptsBD/Sp/ipayment_CreateUpdate.sql`: genera `det_rvapayment` por ítem. La política del cliente (`clicob`) se usa con `POLCLXAGCIA`; lo llama `iReserva_AfterSave` con `POLPAYMENTBYRULES`. Existe `PAYMENTXTOTALTSA`. Si hay un vencimiento manual (porcentaje 0) no se aplica la política del cliente al resto. `[código]`
- `Web/Modules/Common/Reporting/ReportHelper.ts` y `ReportController.cs`: los informes de base ya exportan a PDF y Word (`ConverterHtmlToWord`). `[código]`
- `ReservaForm`, `AgenciaForm`, `ClicobForm`, `PasajeroForm`, `ServicioForm`, `Det_rvaForm`: nombres de campos y solapas. Solapa Observaciones de la reserva = `reserva.Memo`; idioma = `reserva.Oricont`. `[código]`
- Invoice actual: PDF que pasó la usuaria (dos cuentas bancarias, un total, un vencimiento). `[datos]`

## Cambios hechos
- `Entregables/Validacion formato INVOICE-CLIENTE - TSA (marca Softur).docx` y `.pdf`.
- Softur.Serenity: sólo lectura.

## Errores y cómo se resolvieron
- PowerShell no parsea comillas escapadas dentro de `$()` anidados — se usaron comillas simples en los atributos XML.

## Riesgos
- Que el invoice actual de TSA sea `RES4` se infiere por el contenido; la plantilla está en la base del cliente, no en el repo. `[hipótesis]`
- No se verificó qué configuraciones de vencimientos tiene activas TSA. `[hipótesis]`
- El link de imgur del relevamiento (ejemplo de ítem de comisión) no se abrió.

## Pendientes
- [ ] Enviar el documento a TSA y recibir la respuesta de los 8 puntos a validar — usuaria.
- [ ] Definir si se presupuesta — usuaria.
- [ ] Verificar en la base de TSA `POLPAYMENTBYRULES` y `POLCLXAGCIA` — Softur.

## Cómo validar
1. Abrir el PDF: 7 páginas; maqueta con referencias 1 a 8, tablas con los mismos números y tabla de puntos a validar al final.

## Datos que pueden quedar viejos
- Commit de Softur.Serenity consultado — `2a1e6a4088` — (foto al 2026-12-03)
