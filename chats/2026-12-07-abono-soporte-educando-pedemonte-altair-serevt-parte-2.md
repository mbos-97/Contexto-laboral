# Abono de soporte: simulación de +104 % y referencia Budman (parte 2)

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** Softur interno (iTRAFFIC Softur) – Buenos Aires Educando, Pedemonte, Altair, Ser EVT, Budman
- **Actualiza a:** [2026-12-07-abono-soporte-educando-pedemonte-altair-serevt.md](2026-12-07-abono-soporte-educando-pedemonte-altair-serevt.md) y [2026-12-07-aumento-soporte-budman-por-migracion.md](2026-12-07-aumento-soporte-budman-por-migracion.md)

## Objetivo
Agregar al Word el dato de Budman antes de migrar y calcular cuánto quedaría cada cliente con el mismo +104 %, en pesos y en dólares.

## Estado final
Terminado. Word reemplazado en Entregables (mismo nombre).

## Decisiones y por qué
- Los 4 clientes pagan en pesos; ninguno en USD desde 2020 (Educando hasta jun-2020, Altair hasta ene-2014, Ser EVT hasta nov-2011, Pedemonte nunca). [datos]
- % de referencia = 104 %: Budman pasó de USD 73,53 (nov-2024, $ 77.388,43 al cambio 1052,5) a USD 150 neto fijo. El 102 % sale sólo de las primeras reservas a USD 148,76. [datos]
- Cotización para pasar a USD: 1630, la usada en las reservas en dólares de dic-2026 (el dashboard mostraba 1645 el 07/12). [datos]
- Las reservas en pesos tienen Cambio = 1 (no guardan cotización). [datos]
- +104 % = neto actual × 2,04, calculado sobre el neto. [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/Abono soporte - Educando Pedemonte Altair Ser EVT.docx`
- `Services/E_Ventas/Reserva/Retrieve` (campo Cambio). [código]

## Cambios hechos
- Word: tabla con columnas en USD y +104 % (en $ y en USD), más una tabla de referencia con Budman antes y después.

## Errores y cómo se resolvieron
- Criteria de Serenity no acepta `<>`; usar `!=`.

## Riesgos
- Con otra cotización cambian los valores en USD.

## Pendientes
No aplica.

## Cómo validar
Neto × 2,04 y ÷ 1630 contra los valores de la tabla.

## Datos que pueden quedar viejos
- Educando — USD 256,27 hoy → $ 852.143,68 / USD 522,79 con +104 % (foto al 2026-12-07)
- Pedemonte — USD 182,83 → $ 607.934,04 / USD 372,97 (foto al 2026-12-07)
- Altair — USD 319,84 → $ 1.063.544,68 / USD 652,48 (foto al 2026-12-07)
- Ser EVT — USD 129,84 → $ 431.741,68 / USD 264,87 (foto al 2026-12-07)
- Cotización reservas USD dic-2026 — 1630 (foto al 2026-12-07)
