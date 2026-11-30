# iTRAFFIC Cuenca: ítem con planning no deja modificar aunque haya aprobación (reserva IP7109)

**Fecha:** 2026-11-25

## Consulta
Reserva IP7109 (Cuenca): en Editar Items, Actualizar y Borrar deshabilitados; mensaje "Tiene planning asignado, debe limpiar el planning para poder borrar registro". El usuario ya había hecho una aprobación.

## Hallazgo [código]
SP `iEntity_Permisos` (Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iEntity_Permisos.sql, bloque det_rva ~l.1321-1352; mismo texto en iEntity_SubPermisos.sql):
- Si el ítem tiene registros en `det_rva2` unidos a `bloqueo` (planning) → Borrar=0 siempre, Modificar=1.
- Si además config `LRECOSTEOOFFCONPLANNING`=.T. → Modificar=0 salvo que exista en `aprobaciones`: identidad=idreserva, entidad='DETH', status='3' (aprobada) y **fecha = in_ del ítem** (igualdad exacta datetime).
- Otro camino: si `@requiereaprobacion`=1 (por DET_NOBORRARCONAUTORIZA o ítem con fac_det/imputaci) basta DETH status 3 sin fecha.
- Luego otras reglas pueden volver a poner Modificar=0 (autoriza/OP imputada con RVAAPOPNOCANCEL, período cerrado, asiento, etc.).
- El alta de aprobaciones DETH no está en este repo.

## Qué revisar
Aprobación entidad DETH, estado 3, de la misma reserva y con fecha igual al In del ítem (19/11/2026, sin hora); o limpiar el planning; reingresar al ítem tras aprobar.

## Seguimiento: "no funciona; no tiene factura pero sí recibos"
- Los recibos no bloquean Actualizar del ítem [código]: en el recorrido de tablas con iddet_rva, un registro sólo pone Borrar=0 y agrega al mensaje "Id … Tiene N registros en la tabla …". Ese texto no aparece en el mensaje del usuario, así que los recibos están imputados a nivel reserva, no al ítem.
- El IN que activa @requiereaprobacion compara 'imputaci' sin 'dbo.', pero las tablas vienen como 'dbo.imputaci', así que los recibos nunca activan el camino "DETH aprobada sin fecha" (posible bug).
- Por lo tanto el único bloqueo de Modificar es LRECOSTEOOFFCONPLANNING: falta aprobación DETH status 3 con fecha = In del ítem exacto (19/11/2026 00:00). Alternativa: limpiar planning.

## Seguimiento 2: ¿qué más hace LRECOSTEOOFFCONPLANNING?
- En Softur.Serenity tiene un único uso [código]: iEntity_Permisos.sql l.1337. Bloquea Modificar en ítems con planning salvo aprobación DETH status 3 con fecha = In del ítem. No aparece en C# ni TS ni en otros SP; si actúa en otro lado, no es en este repo. No hay que inferir el resto por el nombre ("recosteo off con planning").

## Seguimiento 3: "las condiciones de la aprobación están cumplidas y sigue sin actualizar"
[código] Softur.Serene.Web:
- `Modules/Common/Helpers/_EntityDialog.ts`: onDialogOpen llama UserPermissionService.Permisos (→ iEntity_Permisos vía `Administration/UserPermission/UserPermissionRepository.cs`) y setReadOnly(). Si `!Permisos.Modificar || value` deshabilita Actualizar/Borrar con tooltip = Permisos.Mensaje. OJO: el tooltip muestra el mensaje del SP aunque el bloqueo venga de otro lado.
- `sendOpenDialogNotification` (SignalR notificationHub.openDialog): si otro usuario tiene el ítem abierto → aviso "El usuario X está usando este item ahora… Solo Lectura" y setReadOnly(true). Una sesión colgada puede dejar el ítem "en uso".
- `Modules/E_Ventas/Det_rva/Det_rvaEditorDialog.ts` ~l.1811: segundo control ReservaService.Permisos (iReserva_Permisos) → si !Modificar oculta botones (salvo config EDIT_DETRVA_PERMISOS). En la captura los botones están grisados, no ocultos → el bloqueo viene del primer camino.
- Repo ≠ base del cliente: el SP desplegado en Cuenca puede ser otra versión.
Checklist dado: identidad = idreserva interno (no "IP7109"); in_ sin hora; otro usuario/ sesión con el ítem abierto; probar otro ítem / la reserva; ejecutar iEntity_Permisos <iddet_rva>,'det_rva','iddet_rva',<userId> en la base de Cuenca para ver Modificar real.
