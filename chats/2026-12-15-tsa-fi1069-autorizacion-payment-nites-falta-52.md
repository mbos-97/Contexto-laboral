# TSA FI1069: la AUT automática de payment de NITES suma 1.756 en vez de 1.808

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** TSA (iTRAFFIC TSA)
- **Actualiza a:** No aplica

## Objetivo
Explicar por qué la autorización de pago automática a Nites Tour Operator de la FI1069 (la usuaria dijo primero FI0169) suma USD 1.756 y no 1.808, que es el costo con IVA.

## Estado final
Causa encontrada y confirmada con datos. No se tocó nada en iTRAFFIC ni en el código.

## Decisiones y por qué
- Causa: SP `iAutoriza_GeneratFromDet_rvapayment`. Con config `TSA_AUTORIZAPAYMENT = .T.` arma los renglones con `GROUP BY idreserva, cod_oper, moneda, fecha, importe` y **sin SUM**. Dos payments del mismo operador, con la misma fecha y el mismo importe, quedan en un solo renglón y se pierde uno. Sin esa config suma por operador y fecha (sin bug). [código]
- En la FI1069, los ítems 036 (TRF APTO-HTL Maipú/Luján) y 042 (TRF HTL-APTO) tienen cada uno un payment tipo 2 del 16/12/2026 por USD 52. Quedó uno solo: 1.808 − 52 = 1.756. [datos]
- Solución de fondo: en la rama TSA, agregar `det_rva.iddet_rva` al GROUP BY (o sumar el importe). Paliativo: cambiar la fecha del payment de uno de los dos traslados para que no coincida; una imputación manual sobre la AUT automática se borra cuando se regenera (el SP borra y rearma las imputaciones). [hipótesis]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iAutoriza_GeneratFromDet_rvapayment.sql` (configs `AUTOFROMRULES`, `TSA_AUTORIZAPAYMENT`; `autoriza.idreservapayment`).
- Tablas: `det_rva`, `det_rvapayment` (tipo 1 = venta, tipo 2 = costo), `autoriza`, `imputaci`.
- Servicios usados (sólo lectura): `E_Ventas/Reserva/List`, `E_Ventas/Det_rva/List`, `E_Ventas/DetRvapayment/List`, `G_Proveedores/Imputaci/List`, `G_Proveedores/Autoriza/List`.

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
- La FI0169 de TSA es una reserva de 2023 sin NITES. La correcta era la FI1069.

## Riesgos
Le pasa a cualquier reserva de TSA con dos o más payments iguales del mismo operador en la misma fecha (por ejemplo, traslados de ida y vuelta al mismo precio): la AUT queda por menos.

## Pendientes
- [ ] Corregir el SP en la rama TSA_AUTORIZAPAYMENT — desarrollo — sin fecha.
- [ ] Completar la AUT de la FI1069 por los USD 52 que faltan — TSA — sin fecha.

## Cómo validar
En la FI1069, imputaciones de la AUT 22739 (Nites): 46 + 52 + 182 + 710 + 766 = 1.756. Payments tipo 2 de Nites: 52 + 46 + 710 + 766 + 182 + 52 = 1.808.

## Datos que pueden quedar viejos
- FI1069 = idreserva 4551; AUT 22739 a Nites del 16/12/2026 por 1.756 — (foto al 2026-12-15)
