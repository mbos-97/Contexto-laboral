# Cuenca IOU121: el Ajuste de precio no aparece; la reserva abre en Solo lectura (parte 8)

**Fecha:** 2026-11-27
**Estado:** Diagnóstico parcial; no se modificó nada. Esperando que la usuaria cierre la reserva y diga qué mensaje le da.

## Hallazgos
- Al abrir la IOU121 desde el navegador, la grilla de servicios queda `readonly`: todos los botones (Agregar…, Ajuste de Precio, Ajuste de Costos) con `display:none`. [datos]
- Permisos de la reserva OK (`ReservaService.Permisos`: Modificar = true); el usuario tiene `E_Ventas:Reserva:AjustePrecio`. Estado de la reserva FI, no cerrada; FI no bloquea en el código. [datos + código]
- Causa: bloqueo por concurrencia (`sendOpenDialogNotification`, SignalR `notificationHub.openDialog`): si otra conexión tiene abierto el mismo registro, muestra "El usuario X está usando este item ahora… Solo Lectura" y hace `setReadOnly(true)`. El bloqueo lo tenía el usuario **admin** desde otra conexión abierta a las 13:44 (probablemente la propia usuaria con la reserva abierta). [código + datos]
- El botón Ajuste de precio pide además Moneda en la reserva y se oculta con `Det_rva.ReadOnly` (sin permiso Modificar o diálogo en sólo lectura). [código]

## Softur.Serenity consultado
- `Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEditor.ts` (botones, `set ReadOnly`, permiso `E_Ventas:Reserva:AjustePrecio`).
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaDialog.ts` (`setReadOnly`, `ReservaService.Permisos`).
- `_EntityDialog.sendOpenDialogNotification` (bloqueo por usuario concurrente), leído desde el JS del sitio.
