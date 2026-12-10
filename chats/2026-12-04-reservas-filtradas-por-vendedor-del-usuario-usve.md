# Ventas › Reservas filtradas por el vendedor asociado al usuario (USVE)

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** iTRAFFIC (general; la config se desarrolló para Aymara)
- **Actualiza a:** No aplica

## Objetivo
La usuaria comentó que existe una config que asocia un vendedor al usuario logueado y limita Ventas › Reservas a sus reservas. Se verificó en el código cómo funciona y hasta dónde llega.

## Estado final
Verificado por lectura de código. No se probó en pantalla. La usuaria no planteó todavía un pedido concreto sobre el tema.

## Decisiones y por qué
- Hacen falta dos cosas: config `IT_RVAVENDEDORPORUSUARIO_USVE` activa y un parámetro (`parame`) `Codigo = USVE`, `Descrip` = usuario, `Retorno` = código de vendedor. [código]
- El filtro Vendedor del listado queda fijo con ese vendedor y en sólo lectura. [código]
- Sin parámetro USVE, el usuario ve todas las reservas aunque la config esté activa. [código]
- Se toma un solo vendedor por usuario (el primer USVE que coincide). [código]
- El filtro está sólo en la pantalla (`ReservaGrid.ts`); el servicio de reservas no filtra por vendedor. La config similar por sucursal (`IT_SUCURSALPORUSUARIO`) sí filtra el listado también en el servidor. [código]
- La config no se usa en Presupuestos ni en reportes. Los reportes usan `LIDVENDEDORRESERVALIST`, que precarga el vendedor en el filtro sin bloquearlo. [código]
- En una reserva o presupuesto nuevo, USVE precarga el vendedor; `IT_RVACODVDORRO` lo deja en sólo lectura. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity, `Softur.Serene.Web/Modules/E_Ventas/Reserva/`: `ReservaGrid.ts`, `ReservaDialog.ts`, `ReservaService.cs`, `ReservaService.generated.cs`, `ReservaColumns.generated.cs`.
- `E_Ventas/Presupu/PresupuDialog.ts` y `PresupuGrid.ts`; `Z_Reportes/Reserva_List/Reserva_ListGrid.ts`.
- Tablas `config`, `parame`, `vendedor`, `reserva` (`cod_vdor`).
- Commit `43abd01151` (2026-08-19).

## Cambios hechos
Ninguno en el sistema.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Es una restricción de pantalla, no de seguridad: no reemplaza un permiso por vendedor. [código]
- Un usuario nuevo sin USVE ve todo. [código]

## Pendientes
- [ ] Confirmar con la usuaria qué necesita sobre esta config.

## Cómo validar
Activar la config, cargar el USVE de un usuario de prueba, ingresar con él a Ventas › Reservas: el filtro Vendedor debe verse fijo y el listado sólo con sus reservas.

## Datos que pueden quedar viejos
- Alcance de la config: sólo el listado de Reservas (foto al 2026-12-04, commit `49e94106d0`).
