# Reserva de Forest cobrada con voucher: recibo a cuenta puente y baja del saldo asociada al cliente

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Cuenca del Plata (procedencia F = Forest)
- **Actualiza a:** —

## Objetivo
Responder a una usuaria cómo registrar en iTRAFFIC: recibo de una reserva de Forest cobrada con un voucher, imputado a una cuenta puente, y después dar de baja el saldo de la puente con un comprobante nuevo que quede asociado al cliente del file y se vea en los reportes para conciliar.

## Estado final
Respondido desde el código; no se probó en base ni se modificó nada.

## Decisiones y por qué
- En el recibo cada línea (ítems y formas de cobro, tabla `Rec_rva`) lleva su `Nro_cuenta`, y `iAsiento_CreateRecibo` arma el asiento con esa cuenta por línea. Una línea en la grilla de ítems (Conceptos) **sin reserva** y con cuenta = puente acredita la puente. Si la línea lleva reserva, configs como `LASIENTRECBYTIPOCC`, `LCUENTACLIENTEDEU` o `LCUENTACLIENTEANT` le pisan la cuenta con la de deudores/anticipos. [código]
- Las formas de cobro salen del selector "Formas de Pago Disponible" (`Monedas_FormaCobroPago`), y cada forma trae su cuenta. Para usar la puente como forma de cobro hay que darla de alta como forma de cobro (por ejemplo "Voucher Forest"). [código]
- Recomendación: dos recibos, los dos con el cliente del file en la cabecera: (1) REC del voucher, con el ítem sin reserva y la cuenta puente, y la forma de cobro voucher; (2) recibo de aplicación, con el ítem en la reserva del file y la forma de cobro = cuenta puente. Así queda D puente / H deudores, baja el saldo de la reserva y el comprobante aparece en el saldo y la cuenta corriente del cliente. [hipótesis, a validar en base de prueba]
- Alternativa: Reimputación de recibos (`ReImputacionService.Imputar`). Pasa el saldo sin imputar del recibo a la reserva, pero borra las líneas `Rec_rva` y `Mov_asto` y regenera el asiento del recibo original (`Asiento_CreateSegunComprobante`, "REC"). No deja un comprobante nuevo y la puente desaparece de forma retroactiva, así que sirve menos para conciliar. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serene.Web/Modules/F_Clientes/Recibo/ReciboDialog.ts (grillas Conceptos y FormaCobros)
- Softur.Serene.Web/Modules/F_Clientes/Rec_rva/Rec_rvaConceptosColumns.cs, Rec_rvaConceptosEditor.ts (combo de cuentas), Rec_rvaFormaCobrosEditor.ts
- Softur.Serene.Web/Modules/F_Clientes/ReImputacion/ReImputacionService.cs
- Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iAsiento_CreateRecibo.sql
- Tablas: `Recibo`, `Rec_rva`, `Mov_asto`, `parcuent` (DEU/D2U), `parame` (LDEU/LANT, CONC)

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si la forma de cobro "cuenta puente" no está dada de alta, el recibo 2 no se puede cargar así; la alternativa es la reimputación.
- No se verificó que el reporte de conciliación que usa la usuaria filtre por cliente del recibo.

## Pendientes
- [ ] Probar el circuito en base de prueba de Cuenca: asientos de los dos recibos y saldo de la reserva — usuaria/soporte.
- [ ] Confirmar qué es el "voucher" (de quién y cómo se liquida) para definir la forma de cobro del recibo 1 — usuaria.

## Cómo validar
Cargar los dos recibos en base de prueba y revisar `Mov_asto` (la puente queda en 0), el saldo de la reserva y la cuenta corriente del cliente.

## Datos que pueden quedar viejos
- Ninguno.
