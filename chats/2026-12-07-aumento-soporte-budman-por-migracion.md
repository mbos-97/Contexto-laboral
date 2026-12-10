# Aumento del soporte de Budman por migración a iTRAFFIC

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** Softur interno (iTRAFFIC Softur) – Budman Viajes y Turismo (cliente 113)
- **Actualiza a:** No aplica

## Objetivo
Saber en qué % se aumentó el soporte de Budman cuando migró.

## Estado final
Terminado (respondido en chat, sin documento).

## Decisiones y por qué
- La migración se identifica en enero 2025: el servicio pasa de "ABONO ESPECIAL MINORISTA H/4 TERMINALES" en pesos a "SOPORTE ITRAFFIC PROFESSIONAL H/4 TERMI" en dólares. [datos]
- Último abono en pesos: rva A0D050 (servicio nov-2024) neto $ 77.388,43 / total $ 93.640. Primero en dólares: rva A0D154 (ene-2025) neto USD 148,76 / total USD 180, cambio de la reserva 1052,5. [datos]
- Aumento ≈ 102 % (USD 148,76 × 1052,5 = $ 156.570 vs $ 77.388); con el neto posterior de USD 150 ≈ 104 %. [datos]
- Hubo otro salto grande en oct-2021 (de $ 2.293,88 a $ 4.702,45, +105 %) sin cambio de concepto; no se toma como migración. [hipótesis]

## Archivos, tablas y objetos relevantes
- Servicios `Services/E_Ventas/Reserva/List`, `Reserva/Retrieve` (campo Cambio) y `Det_rva/List` (Descrip, Venta, Total). [código]
- Softur.Serenity: `Softur.Serene.Web/Modules/E_Ventas/Reserva` y `E_Ventas/Det_rva`. [código]

## Cambios hechos
Ninguno (sólo consulta).

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si se usara otra cotización (ej. oficial del día) el % cambia.

## Pendientes
No aplica.

## Cómo validar
Abrir las reservas A0D050 y A0D154 de Budman en iTRAFFIC Softur y comparar importes y cotización.

## Datos que pueden quedar viejos
- Soporte actual Budman — USD 150 neto/mes (rva E05209, nov-2026) (foto al 2026-12-07)
