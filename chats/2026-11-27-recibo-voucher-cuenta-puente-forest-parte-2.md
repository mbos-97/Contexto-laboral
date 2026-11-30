# Recibo con voucher y cuenta puente (Forest), parte 2: la propuesta corregida

- **Fecha:** 2026-11-27
- **Proyecto / cliente:** Cuenca del Plata (procedencia F = Forest)
- **Actualiza a:** [2026-11-27-recibo-voucher-cuenta-puente-forest.md](2026-11-27-recibo-voucher-cuenta-puente-forest.md)

## Objetivo
Corregir la propuesta de dos recibos: la usuaria aclara que en su instalación el recibo siempre toca la cuenta deudora del cliente, así que un recibo sin reserva deja un saldo a favor que no es real.

## Estado final
Propuesta corregida y entregada; no se probó en base.

## Decisiones y por qué
- Dato de la usuaria: el recibo siempre acredita la deudora del cliente asignado, así que la cuenta puente no puede ir en el ítem. La parte 1 queda descartada. [decisión]
- Nuevo paso 1: un solo recibo imputado a la reserva del file, con forma de cobro "Voucher" asociada a la cuenta puente (alta en formas de cobro). Asiento: D puente / H deudores; el file queda en 0, sin saldo a favor. [código: la forma de cobro trae su cuenta]
- Nuevo paso 2 (cuando se liquida el voucher), si tiene que quedar asociado al cliente y al file: par REC + DEV sobre la misma reserva y por el mismo importe. REC: H deudores / D banco. DEV: D deudores / H puente (forma de cobro voucher). En deudores y en el saldo del file netea a 0; queda D banco / H puente. Si no hace falta asociarlo al cliente, alcanza con un asiento manual. [hipótesis, a validar en base de prueba]
- DEV: el importe se carga en positivo (ver [2026-10-30-recibo-devolucion-dev-saldo-negativo.md](2026-10-30-recibo-devolucion-dev-saldo-negativo.md)). [código]

## Archivos, tablas y objetos relevantes
- Ver la parte 1. Además, SP `iLSALDRVA_ForReciboItraffic` (saldos de recibo por tipocc).

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
- La parte 1 suponía que el ítem sin reserva iba a la cuenta elegida; en la instalación de la usuaria va a la deudora del cliente. Se corrigió con el dato de la usuaria.

## Riesgos
- Que la forma de cobro del DEV no vaya al haber como se espera: hay que verificarlo en `Mov_asto`.

## Pendientes
- [ ] Probar el paso 1 y el par REC + DEV en base de prueba de Cuenca — usuaria/soporte.
- [ ] Confirmar quién liquida el voucher y con qué medio — usuaria.

## Cómo validar
Revisar `Mov_asto` de los tres comprobantes: la puente en 0, la deudora del cliente en 0 y el saldo de la reserva en 0.

## Datos que pueden quedar viejos
- Ninguno.
