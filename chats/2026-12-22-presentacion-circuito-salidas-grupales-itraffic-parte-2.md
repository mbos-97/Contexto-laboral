# Presentación: circuito de salidas grupales en iTRAFFIC (parte 2, 8 páginas con marca Softur)

- **Fecha:** 2026-12-22
- **Proyecto / cliente:** Softur, material comercial (base para demos)
- **Actualiza a:** [2026-12-22-presentacion-circuito-salidas-grupales-itraffic.md](2026-12-22-presentacion-circuito-salidas-grupales-itraffic.md)

## Objetivo
Aplicar la revisión de la usuaria: reducir a 8 páginas como máximo, pasar a la marca Softur y sumar la pasarela de pago.

## Estado final
v2 terminada. La usuaria va a mandar capturas reales de los módulos para reemplazar las pantallas ilustrativas.

## Decisiones y por qué
- Las presentaciones van con la marca Softur de siempre (Marfil, Tinta, Naranja, DM Serif Display / DM Sans), aunque el modelo de referencia tenga otra estética. `[decisión]`
- Máximo 8 páginas: portada, circuito, paquete, salida y reglas, autoinscripción y doble impacto, autogestión y cobro online, gestión interna, reportes. `[decisión]`
- Paquete: sólo títulos, sin descriptivos. `[decisión]`
- Se sacaron: tipos de grupo como página, pasajeros previstos y liberados, moneda e importes, grupo o institución, mensajes con la agencia. `[decisión]`
- Cobro online: el pasajero paga la cuota por pasarela, el recibo se genera solo en iTRAFFIC, imputado a la cuenta corriente y a la reserva, y queda para descargar en la autogestión. `[decisión]`

## Archivos, tablas y objetos relevantes
- Entregable: `Entregables/Presentacion - Circuito Salidas Grupales iTRAFFIC (marca Softur) v2.pdf`.
- `FCobro_CuponChequera`: lo cobrado por cuota sale de `rec_rva` por reserva y `Nro_cuotas`. `iRecibo_createfromPaymentsInterfaces`: crea recibos de pagos que entran por interfaz y su asiento. `[código]`

## Cambios hechos
- PDF v2 nuevo; la v1 (15 páginas) queda sin cambios.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- La descarga del recibo desde la autogestión la indicó la usuaria; esa app no está en Serenity y no se verificó. `[decisión]`

## Pendientes
- [ ] Recibir las capturas reales y reemplazar las pantallas ilustrativas (usuaria / Claude).

## Cómo validar
Comparar la v2 con los tachados y comentarios de la revisión.

## Datos que pueden quedar viejos
No aplica.
