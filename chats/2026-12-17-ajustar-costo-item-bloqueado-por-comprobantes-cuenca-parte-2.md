# Ajustar costo IOZ120 — error LVALCLIENTERECIBO (parte 2)

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Cuenca del Plata — iTRAFFIC
- **Actualiza a:** [2026-12-17-ajustar-costo-item-bloqueado-por-comprobantes-cuenca.md](2026-12-17-ajustar-costo-item-bloqueado-por-comprobantes-cuenca.md)

## Objetivo
Ver si desactivando `LVALCLIENTERECIBO` se puede grabar el ajuste en IOZ120 (la alerta vista por la usuaria al grabar).

## Estado final
Respondido desde el código, con la captura de la alerta. No se tocó el iTRAFFIC del cliente.

## Decisiones y por qué
- La alerta no es el bloqueo de ítems (`iReserva_Permisos`): sale de `Itraffic_ValidEnt` al grabar **cualquier** cambio de la reserva (entidad reserva). Corta si algún recibo de la reserva (`Rec_rva` → `Recibo`) es de un cliente distinto al cliente actual de la reserva (`reserva.cod_agcia <> recibo.cod_agcia`). A diferencia de `LVALCLIENTEFACTURA`, no acepta el cliente secundario (`cod_agcia2`): un recibo al secundario dispara el error en cada grabación. `[código]`
- Se saltea si la config vale exactamente `.F.` (si no existe, valida) o si el usuario es admin: username `admin`, o rol `admin` con `VALIDXROLADMIN = .T.`. `[código]`
- Con `.F.` se graba la reserva, pero no destraba el ítem si `iReserva_Permisos` lo deja en sólo lectura: el ajuste igual conviene por Ajuste de Costos (que también graba la reserva y también chocaba con esta alerta). `[código]`
- Sugerencia: grabar con usuario admin, o pasar la config a `.F.` sólo para esta grabación y volverla a `.T.`, después de revisar por qué el recibo tiene otro cliente. `[decisión]` (pendiente de OK de la usuaria)

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/Itraffic_ValidEnt.sql` (~l. 1349 `@esadmin`; ~l. 3840 `LVALCLIENTERECIBO`; justo antes `LVALCLIENTEFACTURA`)
- Tablas: `reserva`, `Rec_rva`, `Recibo`, `config`, `users`, `UserRoles`, `roles`

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- La config es global: con `.F.` cualquiera puede cambiar el cliente de reservas con recibo de otro cliente.

## Pendientes
- [ ] Revisar en IOZ120 a qué cliente está el recibo vs. el cliente de la reserva — usuaria.

## Cómo validar
Comparar cliente de la reserva con el del recibo; grabar con admin o con la config en `.F.`.

## Datos que pueden quedar viejos
Código al 2026-12-17.
