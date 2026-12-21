# AUT automática por política de pago: reserva DI0004 de Pablo Arenas no la generó

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Pablo Arenas (instancia `iTraffic_PabloArenas`)
- **Actualiza a:** [2026-12-21-autorizacion-automatica-politica-pago-operador-eventual.md](2026-12-21-autorizacion-automatica-politica-pago-operador-eventual.md)

## Objetivo
Ver por qué la reserva DI0004 (con un eventual) no generó la autorización de pago automática.

## Estado final
Completo (diagnóstico). Sin cambios en iTRAFFIC: sólo lectura (servicios Retrieve/List desde la sesión abierta en Chrome).

## Decisiones y por qué
- Causa: el eventual de la DI0004 está cargado con el operador **WELCOMEBEDS cod 40 (abrev WM)**, que no tiene política de pago. La política (30 días, 100 %) está en **otro operador también llamado WELCOMEBEDS, cod 254 (abrev PLANETBUSI)**. Es la única política cargada en la base. `[datos]`
- El circuito no filtra por eventual (ver parte 1); el eventual no es el problema. `[código]`

## Archivos, tablas y objetos relevantes
- Reserva DI0004 (Id 27388): 1 ítem EV "TEST EVENTUAL AUT DE PAGO", cod_oper 40, USD, costo 10, estado OK; fecha de reserva 21/12/2026, salida 30/01/2026. `[datos]`
- Configs: `POLPAYMENTBYRULES`, `AUTOFROMRULES`, `TSA_AUTORIZAPAYMENT`, `PAYMENTXTOTALTSA` en `.T.`. `[datos]`
- `Operpag`: un solo registro (cod_oper 254, Cantdias 30, Porcentaje 100). `Autoriza`: ninguna con `idreservapayment`. `[datos]`

## Cambios hechos
- Ninguno.

## Riesgos
- Dos operadores con el mismo nombre: al cargar el ítem se puede elegir el que no tiene política.
- La salida (30/01/2026) es anterior a la fecha de reserva: la fecha de la AUT quedaría en la fecha de reserva (el SP toma la mayor). `[código]`

## Pendientes
- [ ] Usuaria: cambiar el operador del eventual a cod 254 (o cargar la política en el 40) y guardar la reserva.

## Cómo validar
1. Con el operador correcto, guardar DI0004 → Proveedores › Autorizaciones: AUT de WELCOMEBEDS por USD 10 imputada a DI0004.

## Datos que pueden quedar viejos
- Operadores, políticas y reserva de la base de Pablo Arenas — (foto al 2026-12-21)
