# TSA FI1190: mismo error de la AUT automática de payment (Zona Patagonia)

- **Fecha:** 2026-12-15
- **Proyecto / cliente:** TSA (iTRAFFIC TSA)
- **Actualiza a:** [2026-12-15-tsa-fi1069-autorizacion-payment-nites-falta-52.md](2026-12-15-tsa-fi1069-autorizacion-payment-nites-falta-52.md)

## Objetivo
Confirmar si la FI1190 tiene la misma falla que la FI1069.

## Estado final
Confirmado: es la misma causa. No se modificó nada.

## Decisiones y por qué
- Zona Patagonia en la FI1190: ítem 019 (TRF HTL-APTO) con payment de costo de 79; ítems 028 (TRF APTO-HTL CHA) y 029 (TRF CHA HTL-FTE HTL) con 521 cada uno. Los tres pagos tienen fecha 26/12/2026. Correcto: 79 + 521 + 521 = 1.121. La AUT 26028 tiene imputados 79 + 521 = 600: el SP `iAutoriza_GeneratFromDet_rvapayment` (rama `TSA_AUTORIZAPAYMENT`) juntó los dos de 521. [datos] [código]

## Archivos, tablas y objetos relevantes
Los de la memoria anterior. FI1190 = idreserva 4735.

## Cambios hechos
Ninguno.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
Ya son dos reservas con el mismo problema: es sistemático en TSA y no un caso aislado.

## Pendientes
- [ ] Corregir el SP — desarrollo — sin fecha.
- [ ] Completar la AUT 26028 de la FI1190 por los 521 que faltan — TSA — sin fecha.

## Cómo validar
Imputaciones de la AUT 26028 = 600; payments tipo 2 de Zona Patagonia = 1.121.

## Datos que pueden quedar viejos
- AUT 26028 por 600, fecha 26/12/2026 — (foto al 2026-12-15)
