# Subdiario Compras "Factura mensual con detalle IMPUTACION": columna Cuenta muestra la del operador

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC / Softur.Serenity (reporte hecho para Si, viajo)
- **Actualiza a:** [2026-11-23-comprobante-entrega-subdiario-compras-desglose-reserva-si-viajo.md](2026-11-23-comprobante-entrega-subdiario-compras-desglose-reserva-si-viajo.md)

## Objetivo
Ubicar el reporte en Serenity y explicar qué hace falta para que la columna CUENTA muestre la cuenta imputada en el detalle de la factura (`fac_ing`) y no la del operador.

## Estado final
Completo (análisis). Sin cambios en código.

## Decisiones y por qué
- La causa está en el SP, no en el template: el template sólo pinta `nro_cuenta` y `nombrecuent`. `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity (sólo lectura, `git pull` previo), último commit del SP `6c09c5bb38` (2026-11-21): `[código]`
  - `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iLFACTPRO_ListItrafficfromfac_ing.sql`: `isnull(Op.Nro_cuenta,'') AS nro_cuenta`, `isnull(Plan_cta.Nombre,'sin cuenta') as nombrecuent`, con `left join Plan_cta on Plan_cta.Nro_cuenta = op.Nro_cuenta` → cuenta del **operador**. El FROM ya tiene `inner join fac_ing fi`.
  - `Softur.Serene.Model/Modules/G_Proveedores/Entities/Fac_ingRow.generated.cs`: `fac_ing.Cuenta` (Size 120, FK a `Plan_cta.Nro_cuenta`) = cuenta imputada en cada línea del detalle. También `fac_ing.Centrocost`.
  - `Softur.Serene.Web/Modules/Reports/Templates/FACTURACOMPRA1CONBYFAC_ING.cshtml`: columnas Nro cuenta (`nro_cuenta`) y Cuenta (`nombrecuent`).
  - `InformesWebDefaultInsert2023.sql`: `Informesweb` Modulo `FACTURACOMPRALIST`, Nombre `FACTURACOMPRA1CONBYFAC_ING`.

## Cambios hechos
- Ninguno.

## Riesgos
- Cambio propuesto (desarrollo): en el SP usar `isnull(nullif(rtrim(fi.Cuenta),''), Op.Nro_cuenta)` como `nro_cuenta` y hacer el join a `Plan_cta` con esa misma expresión. Ojo: la columna temporal `nro_cuenta` es `varchar(30)` y `fac_ing.Cuenta` admite 120. `[hipótesis]`
- El centro de costo hoy toma el primero no vacío de la factura (`top 1`), no el de la línea; se puede pasar a `fi.Centrocost`. `[código]`

## Pendientes
- [ ] Pedir el cambio a desarrollo — usuaria.

## Cómo validar
1. Factura con dos líneas en `fac_ing` a cuentas distintas: el reporte debe mostrar una cuenta por fila, distinta a `operador.Nro_cuenta`.

## Datos que pueden quedar viejos
- Lógica del SP — (foto al 2026-12-21, commit `6c09c5bb38`)
