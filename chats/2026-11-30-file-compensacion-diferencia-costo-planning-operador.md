# File de compensación por diferencia entre costo de plannings y factura del operador

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Softur — iTRAFFIC receptivo (cliente no indicado)
- **Actualiza a:** No aplica. Relacionado con [2026-11-16-proceso-administrativo-contable-trips-south-america.md](2026-11-16-proceso-administrativo-contable-trips-south-america.md) y [2026-11-06-circuito-viaticos-choferes-autorizacion-anticipo.md](2026-11-06-circuito-viaticos-choferes-autorizacion-anticipo.md)

## Objetivo
Pagar a un operador una AUT imputada a plannings que suman ~89 M de costo cuando el operador factura ~85 M (diferencia ~4 M por servicios no dados que faltan cancelar). El jefe propone un "file de compensación" que vaya bajando a medida que se cancelan.

## Estado final
Respondido en el chat con dos caminos; sin probar en base.

## Decisiones y por qué
- En la imputación de la AUT el importe por ítem es editable y sólo se valida que no supere el saldo (con `LRECOSTEOXAUTORIZA` apagado): se puede imputar **parcial**. `[código]`
- Con `NOIMPUTASALDOMENORACERO = .T.` el SP borra los ítems con saldo ≤ 0, así que un ítem de compensación con **costo negativo** no aparece para imputar; revisar esa config antes. `[código]`
- Recomendación: si se identifican los servicios de la diferencia, AUT imputada parcial (85 M) dejando esos ítems sin autorizar; al cancelarlos el saldo pendiente se va a 0 sin file ficticio. Si no se identifican, file de compensación del mismo operador con un servicio de costo −4 M ("Diferencia a conciliar"), AUT = plannings 89 M + compensación −4 M = 85 M; cada cancelación en un planning se acompaña de recostear la compensación por el mismo monto hasta 0. Queda saldo a favor en el ítem cancelado y saldo negativo en la compensación (netean por operador). `[hipótesis]`

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene/Softur.Serene.Web/Modules/G_Proveedores/Imputaci/ImputaciAutorizaEditor.ts` (validación Importe ≤ Saldo, ~l. 350)
- `Softur.Serene/Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iLSALDPROV_ForOPA_FPP_Itraffic.sql` (`NOIMPUTASALDOMENORACERO`, ~l. 2152)
- Tablas: `Autoriza`, `Imputaci`, `Det_rva`, `Config`

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- La AUT del planning no se regenera si cambia el costo: los ítems cancelados después de autorizar quedan con autorizado > costo.
- Si nadie recostea la compensación al cancelar, el file queda abierto y el saldo del operador deja de reflejar la realidad.

## Pendientes
- [ ] Probar en base de prueba: reserva con costo negativo imputable en la AUT (config `NOIMPUTASALDOMENORACERO`) y la imputación parcial — usuaria.

## Cómo validar
`select Variable, Valor from Config where Variable in ('NOIMPUTASALDOMENORACERO','LRECOSTEOXAUTORIZA','LFILTRASALDOPROV')`; luego Saldo Proveedor con "?nro de planning" para ver pendiente por ítem.

## Datos que pueden quedar viejos
Código al 2026-11-30.
