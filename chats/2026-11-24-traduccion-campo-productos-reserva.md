# Traducción del campo "Productos" de la reserva (solapa Mas Datos)

## Objetivo
Cambiar el rótulo del campo "Productos" (solapa Mas Datos de la reserva) por "Nombre grupo".

## Estado
Clave ubicada. No se cambió en iTRAFFIC: la extensión Claude in Chrome no estaba conectada.

## Hallazgos
- Campo `Productos` de `ReservaForm` (lookup de `parame` código `TPRO`), rótulo con `DisplayNameFromTraduction` (default "Cat.Producto..").
- Clave: `Db.Reserva.Productos.DisplayName` → valor "Nombre grupo". `[código]`
- En `user.texts.invariant.json` del repo esa clave vale "Tipo de Cama" (otro cliente): el texto es por cliente.
- La grilla de reservas (`ReservaColumns`) usa la misma clave (columna oculta por defecto, `.Visible`).
- Las traducciones se leen al iniciar el sitio: puede hacer falta refrescar/reiniciar.

## Fuentes consultadas (Softur.Serenity)
- Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaForm.generated.cs (Productos)
- Softur.Serene.Web/Modules/E_Ventas/Reserva/ReservaColumns.generated.cs
- Softur.Serene.Web/Modules/Common/DisplayNameFromTraductionAttribute.cs
- Softur.Serene.Web/App_Data/texts/user.texts.invariant.json
- Softur.Serene.Model/Modules/E_Ventas/Entities/ReservaRow.generated.cs (tabla reserva, columna Productos)
