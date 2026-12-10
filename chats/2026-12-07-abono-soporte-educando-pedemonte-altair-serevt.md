# Abono mensual de soporte: Buenos Aires Educando, Pedemonte, Altair y Ser EVT

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** Softur interno (iTRAFFIC Softur, base iTraffic_Softursa) – clientes de soporte
- **Actualiza a:** No aplica

## Objetivo
Saber cuánto paga de soporte cada cliente y armar una tabla en Word.

## Estado final
Terminado. Word en Entregables.

## Decisiones y por qué
- El abono se toma de la reserva mensual de soporte de cada cliente (campo Observ = "Soporte TRAFFIC h/N ..."); se usó la de diciembre 2026. [datos]
- Moneda P = pesos. Neto = Prec_neto; total con IVA = Total. [datos]

## Archivos, tablas y objetos relevantes
- iTRAFFIC Softur › Ventas › Reservas (`E_Ventas/Reserva`), servicio `Services/E_Ventas/Reserva/List`, filtro por Nombreagencia_cod_agcia. [código]
- Softur.Serenity: `Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaPage.cs` (ruta) y `ReservaEndpoint.generated.cs`. [código]
- Códigos de cliente (agencia): Buenos Aires Educando 342, Pedemonte 268, Altair Travel and Service 2385, Ser EVT 153. [datos]
- `Entregables/Abono soporte - Educando Pedemonte Altair Ser EVT.docx`

## Cambios hechos
- Creado el Word con la tabla (solo lectura en iTRAFFIC, no se modificó nada).

## Errores y cómo se resolvieron
- No hay Python ni Node — el Word se generó con Word por COM desde PowerShell.

## Riesgos
- Los abonos se ajustan todos los meses: los importes vencen rápido.

## Pendientes
No aplica.

## Cómo validar
Abrir en iTRAFFIC Softur las reservas E05210, A0F125, A0F069 y A0F134 y comparar importes.

## Datos que pueden quedar viejos
- Buenos Aires Educando — h/14 usuarios — neto $ 417.717,49, total $ 417.717,49 (sin IVA) — rva E05210 (foto al 2026-12-07)
- Pedemonte — h/8 terminales — neto $ 298.006,88, total $ 360.588,32 — rva A0F125 (foto al 2026-12-07)
- Altair — h/14 usuarios — neto $ 521.345,43, total $ 630.827,97 — rva A0F069 (foto al 2026-12-07)
- Ser EVT — h/6 terminales — neto $ 211.638,08, total $ 256.082,08 — rva A0F134 (foto al 2026-12-07)
- Ajuste noviembre → diciembre ≈ 1,9 % (foto al 2026-12-07)
