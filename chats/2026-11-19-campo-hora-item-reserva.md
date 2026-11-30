# Campo "Hora" en el ítem de reserva (Det_rva)

- **Fecha:** 2026-11-19
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Saber cómo mostrar el campo "Hora" del ítem de reserva (sección Característica de la Tarifa, junto a Cat. Cupo / Sel. CatCupo) y si depende de una traducción.

## Estado final
Terminado (respuesta dada).

## Decisiones y por qué
- En el formulario del ítem el campo "Hora" viene visible por defecto, pero `Det_rvaEditorDialog.ts` lo oculta junto con "Cat. Cupo" y "Sel. CatCupo" si la config `IT_ITEMESTADOCUPO` ("CONTROL CUPOS DE HOTELES") no está en `.T.`. [código]
- En la grilla de ítems de la reserva la columna Hora viene oculta (`Det_rvaColumns`, `VisibleFromTraduction(false)`). Se muestra con la traducción `Db.Det_rva.Hora.Visible` = `true`. [código]
- La clave de traducción es `Db.<Entidad>.<Campo>.Visible`, donde la entidad es el nombre del archivo sin Row/Form/Columns. Por eso formulario y grilla comparten la misma clave: con `false` se oculta en los dos lugares. [código]
- Etiqueta: `Db.Det_rva.Hora.DisplayName`. El campo es de sólo lectura al crear el ítem y editable al editar uno existente; se completa con la hora de la categoría de cupo elegida en "Sel. CatCupo". [código]

## Archivos, tablas y objetos relevantes
- Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaForm.generated.cs (prop. Hora)
- Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaColumns.generated.cs (prop. Hora)
- Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEditorDialog.ts (oculta Categocupo/CategocupoChoise/Hora sin IT_ITEMESTADOCUPO; setea Hora desde CategocupoChoise)
- Softur.Serene.Web/Modules/Common/VisibleFromTraductionAttribute.cs y DisplayNameFromTraductionAttribute.cs
- Config `IT_ITEMESTADOCUPO` (ConfigDefault.sql, idconfig 2449)

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Las traducciones se leen al iniciar el sitio (atributos): puede hacer falta refrescar traducciones o reiniciar la aplicación para ver el cambio.

## Pendientes
No aplica.

## Cómo validar
Cargar `Db.Det_rva.Hora.Visible` = `true` y abrir una reserva: la columna Hora debe verse en la grilla de ítems. Con IT_ITEMESTADOCUPO = .T., el campo se ve en el formulario del ítem.

## Datos que pueden quedar viejos
- Código de Det_rva — (foto al 2026-11-19)
