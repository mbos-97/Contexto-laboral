# TSA AUT automática de payment: verificación de la causa en el SP

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** TSA (iTRAFFIC TSA)
- **Actualiza a:** [parte 2](2026-12-15-tsa-fi1069-autorizacion-payment-nites-falta-52-parte-2.md)

## Objetivo
Confirmar que el SP descarta un pago cuando hay dos del mismo operador, con la misma fecha y el mismo importe.

## Estado final
Confirmado.

## Decisiones y por qué
- El commit 8fa12f5842 (03/04/2024, "Modificacion para politicas pago TSA") cambió `sum(importe)` por `importe` y agregó `importe` al GROUP BY, para tener una imputación por importe. Sin agregación, el GROUP BY deja un solo renglón por cada combinación de operador + fecha + moneda + importe que se repite. Después, cada renglón busca la AUT existente del mismo operador, reserva, fecha y moneda, así que todos caen en la misma AUT. [código]
- Los datos lo confirman: si se usara la otra rama (sin la config) habría un solo renglón sumado por operador y fecha; en cambio aparece un renglón por importe distinto. [datos]
- No se pudo ver el SP instalado en la base de TSA; se asume igual al del repo. [hipótesis]
- Corrección sugerida: agregar `det_rva.iddet_rva` al GROUP BY de la rama TSA. [hipótesis]

## Archivos, tablas y objetos relevantes
`iAutoriza_GeneratFromDet_rvapayment.sql` (lo llama `iReserva_AfterSave.sql`).

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
Afecta a todas las reservas de TSA con pagos repetidos desde abril de 2024.

## Pendientes
- [ ] Corrección del SP — desarrollo.

## Cómo validar
Ver el diff del commit 8fa12f5842 en Softur.Serenity.

## Datos que pueden quedar viejos
No aplica.
