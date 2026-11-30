# Ajuste de costo con valor negativo (Cuenca del Plata)

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Cuenca del Plata — iTRAFFIC
- **Actualiza a:** No aplica. Relacionado con [2026-11-30-file-compensacion-diferencia-costo-planning-operador.md](2026-11-30-file-compensacion-diferencia-costo-planning-operador.md)

## Objetivo
Cargar un ajuste de costo negativo (escribiendo "-") para dejar una diferencia a favor de Cuenca en la cuenta corriente del proveedor/operador del ítem de ajuste.

## Estado final
Respondido desde el código; no se tocó el iTRAFFIC del cliente (la pestaña abierta no era visible para la sesión).

## Decisiones y por qué
- No hay configuración para que el campo "Costo" (a llegar) del diálogo **Ajuste de Costos** acepte negativos: es el único campo del form sin `[DecimalNegEditor]`, así que usa el `DecimalEditor` estándar (mínimo 0). Habilitarlo requiere desarrollo (agregar el atributo). `[código]`
- No hace falta: el diálogo calcula el eventual como `Costo a llegar − Costo actual` (`ActEventual`). Seleccionando los ítems del operador y escribiendo un costo a llegar **menor**, el eventual "AJUSTE DE COSTO - <operador>" sale negativo (el campo del eventual sí es `DecimalNegEditor`), con el operador/proveedor de los ítems. `[código]`
- Alternativa: cargar el ítem a mano; `Costo`/`Costol` del ítem (`Det_rvaForm`) sí usan `DecimalNegEditor` y aceptan "-". `[código]`
- Si después se imputa en AUT, revisar `NOIMPUTASALDOMENORACERO` (ver memoria relacionada). `[código]`

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene.Web/Modules/E_Ventas/Reserva/AjusteCosto/AjusteCostoForm.cs` (fCosto sin DecimalNegEditor, l. 86-87)
- `.../AjusteCosto/AjusteCostoDialog.ts` (`ActEventual`, validación eventual ≠ 0)
- `.../E_Ventas/Reserva/ReservaDialog.ts` (`AjusteCosto()`, ~l. 908: crea el eventual con `Cod_oper`/`Cod_prov`, `TEXTOAJUSTECOSTO`)
- `.../Modules/Common/Helpers/DecimalNegEditor.ts` (minValue negativo)
- `.../E_Ventas/Det_rva/Det_rvaForm.generated.cs` (Costo/Costol con DecimalNegEditor)
- Tablas: `Det_rva`, `Eventual`

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Si los ítems seleccionados son de distintos operadores, el diálogo deja operador/proveedor vacío: seleccionar sólo ítems de un mismo operador.

## Pendientes
- [ ] Probar en Cuenca el ajuste con costo a llegar menor y ver el saldo en la cta. cte. del proveedor — usuaria.

## Cómo validar
Reserva → Ajuste de Costos → seleccionar ítems del operador → Costo a llegar menor → el bloque "Eventual" muestra el importe negativo → aceptar y grabar; ver Saldo Proveedor.

## Datos que pueden quedar viejos
Código al 2026-11-30.
