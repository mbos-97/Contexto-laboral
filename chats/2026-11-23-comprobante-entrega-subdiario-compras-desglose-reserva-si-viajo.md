# Comprobante de entrega: subdiario de compras con desglose por reserva para Si, viajo

- **Fecha:** 2026-11-23
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Si, viajo (instancia SRITour)
- **Actualiza a:** No aplica (formato tomado de [2026-11-02-comprobante-entrega-descarga-multiple-facturas-tolkeyen-parte-2.md](2026-11-02-comprobante-entrega-descarga-multiple-facturas-tolkeyen-parte-2.md))

## Objetivo
Armar el comprobante de entrega, con marca Softur, del pedido de Si, viajo: en Reportes / Factura compra list, un reporte "subdiario de compra desglose reserva" con una línea por reserva imputada a cada factura y el costo asignado; filtros moneda, moneda consulta, fecha de comprobante y fecha de reserva.

## Estado final
Parcial. Documento terminado (3 páginas, .docx y .pdf). Hay diferencias entre lo pedido y lo que hace el sistema hoy (ver Riesgos), informadas a la usuaria.

## Decisiones y por qué
- Se reutilizó el paquete OOXML del comprobante Tolkeyen (portada estándar con texto de aceptación, 01 Esquema funcional, columnas, A tener en cuenta). `[decisión]`
- El documento describe el sistema como funciona hoy: el paso nombra el reporte "Factura menssual con detalle IMPUTACION" y no menciona el filtro de Fecha Reserva. `[decisión]`
- Capturas: las dos que pasó la usuaria (pantalla con el menú y reporte generado). `[datos]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity (sólo lectura, `git pull` previo), commit `6c09c5bb38` del 2026-11-21 ("reporte de SRI con detalle de imputacion de file"): `[código]`
  - `Softur.Serene.Web/Modules/Reports/Templates/FACTURACOMPRA1CONBYFAC_ING.cshtml`: columnas Fecha, Tipo comprobante, Tipo ABC, Nro comp, Tipo comp, RVA, Nro cuenta, Cuenta, Razón social, Total, y TOTAL GENERAL al pie.
  - `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp_Configs/InformesWebDefaultInsert2023.sql`: alta en `Informesweb` (Modulo `FACTURACOMPRALIST`, Nombre `FACTURACOMPRA1CONBYFAC_ING`, Titulo "Factura menssual con detalle IMPUTACION", SP `iLFACTPRO_ListItrafficfromfac_ing`).
  - `.../ScriptsBD/Sp/iLFACTPRO_ListItrafficfromfac_ing.sql`: una fila por cada línea de `fac_ing` (join `fac_prov`–`fac_ing`), Total = `fac_ing.importe` × cambio a la moneda de consulta; NCC en negativo; filtra por `fec_comp`, `fecarga`, `cod_oper` y `moneda`; sin rango de `fec_comp` toma 100 registros.
- Entregables: `Comprobante de entrega - Subdiario de compras con desglose por reserva - Si, viajo (marca Softur).docx` y `.pdf`.

## Cambios hechos
- Se crearon el .docx y el .pdf. Sin cambios en iTRAFFIC ni en Softur.Serenity.

## Errores y cómo se resolvieron
- Script de armado: la función `R` chocaba con el alias `r` (Invoke-History) de PowerShell — se renombró a `Add-Run`.

## Riesgos
- El nombre del reporte es "Factura menssual con detalle IMPUTACION" (con errores de tipeo; la cabecera del reporte dice "IMPUTACIONN"), no "subdiario de compra desglose reserva" como se pidió. `[código]` `[datos]`
- El SP recibe `@fec_rvadesde` / `@fec_rvahasta` pero no los usa en el WHERE: la fecha de reserva aparece en la cabecera de filtros pero no filtra. `[código]`
- Al ser una fila por línea de imputación (`fac_ing`), si una factura tiene dos líneas a la misma reserva sale dos veces, no agrupada. `[código]`

## Pendientes
- [ ] Definir con desarrollo si se corrige el nombre del reporte y el filtro de fecha de reserva antes de enviar — usuaria.

## Cómo validar
1. Abrir el PDF: página 1 portada estándar; página 2 Esquema funcional con figuras 1 y 2; página 3 Columnas del reporte y A tener en cuenta.

## Datos que pueden quedar viejos
- Título del reporte en `Informesweb` — "Factura menssual con detalle IMPUTACION" — (foto al 2026-11-23)
- Versión iTRAFFIC en la captura — v.2026.11.06.9 — (foto al 2026-11-23)
