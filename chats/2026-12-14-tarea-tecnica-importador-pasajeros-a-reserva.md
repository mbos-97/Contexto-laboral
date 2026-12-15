# Tarea técnica: importador de pasajeros a reserva

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur / iTRAFFIC — desarrollo (sin cliente nombrado)
- **Actualiza a:** No aplica

## Objetivo
Armar la tarea técnica para desarrollar un importador de pasajeros que los asocie a una reserva, tomando como base la plantilla existente (Varios › Importar Inf., tipo Pasajero, plantilla PorNroCol). Obligatorios: código de reserva, tipo de pax (adulto/child/infante), apellido, nombre, fecha de nacimiento y número de documento; indicar qué va vacío o en 0.

## Estado final
Terminado. `Entregables/Tarea tecnica - Importador de pasajeros a reserva (marca Softur).docx` (+ `.pdf`), 1 página.

## Decisiones y por qué
- El tipo **Pasajero** (SP `IImport_Pasajero`, plantilla `PorNroCol`: isBy = 2 por número de columna, separador `;`, filas por ENTER, fileType 1 = txt, sin fila de títulos) sólo inserta en `Pasajero`; no asocia a reserva. `[código]`
- El vínculo pasajero–reserva es `Rvapax` (NotNull: `Idreserva`, `Item_pax` (4), `Idtipopaxe`). El tipo de pax por edad es `Tipopaxe`: 1 ADU, 2 CHD, 3 INF. El código de reserva visible es `Reserva.Rva` (6). En `Pasajero` sólo `Apellido` es NotNull. `[código]`
- Se pidió un tipo nuevo (no tocar el actual). Columnas: 1 código de reserva, 2 tipo de pax, 3 apellido, 4 nombre, 5 fecha nac. dd/mm/aaaa, 6 nro. documento. `[decisión]` (orden: criterio propio)
- Resto de los campos: vacíos (NULL) en `Pasajero` y `Rvapax.Tipohab`/`Idcuotacol`; en 0 `Entrego`, `Inactivo`, `Imp_tour`, `Imp_ccero`, `Imp_minimo`; fijos `Idtipopax` = 1 y `Fec_incorp` = fecha de importación, igual que `Rva_Pax_updatefromclaveimport`. `[código]` `[decisión]`
- `Item_pax` correlativo después de los pasajeros existentes; si hay errores (reserva inexistente, obligatorio vacío, tipo de pax inválido, fecha inválida) no se importa nada y se informa línea y motivo. `[decisión]` (criterio propio)
- Formato según [[feedback-tareas-tecnicas-breves]]: 1 hoja, viñetas, captura recortada debajo, maqueta del archivo al final (datos ficticios).

## Archivos, tablas y objetos relevantes
Softur.Serenity (sólo lectura, `git pull` previo): `[código]`
- `Softur.Serene.Model/Migrations/DefaultDB/Scripts/DefaultDB_20200128_073900_Planilla_Import_Pasajero.sql` — tipo Pasajero, plantilla PorNroCol, 44 columnas.
- `.../ScriptsBD/Sp/IImport_Pasajero.sql` — insert directo en `Pasajero`.
- `.../ScriptsBD/Sp/IImport_PasajeroGrupo.sql` y `Sp_Configs/PlantillaImport_PasajeroGrupo.sql` — variante estudiantil (contrato/plan) con `iPasajero_CreateUpdate`.
- `.../ScriptsBD/Sp/Rva_Pax_updatefromclaveimport.sql`, `iRvapax_Insert.sql`, `fsp_GetIdTipoPaxe.sql`; `ScriptsBD/DataDefault/TipoPaxEDefault.sql`.
- `Softur.Serene.Model/Modules/E_Ventas/Entities/RvapaxRow.generated.cs`, `PasajeroRow.generated.cs`, `ReservaRow.generated.cs`.
- `Softur.Serene.Web/Modules/N_Varios/ImportFile/Enums.cs`, `Parsers/ParserTxt.cs`.

## Cambios hechos
- Se creó el .docx y el .pdf (generador `gen_tt.ps1` en scratchpad, no persiste; paquete base Aymara).

## Errores y cómo se resolvieron
- Grep sobre todo el repo excede el tiempo — buscar por nombre de archivo en `ScriptsBD/Sp`.

## Riesgos
- No se definió qué hacer si el pasajero ya existe en el maestro (mismo documento): la tarea indica crearlo siempre. `[hipótesis]`
- Edades vs tipo de pax: no se valida que la fecha de nacimiento coincida con ADU/CHD/INF. `[hipótesis]`

## Pendientes
- [ ] Confirmar con la usuaria si se reutiliza el pasajero existente por documento y si se valida la edad contra el tipo de pax.

## Cómo validar
1. PDF de 1 página: captura del Nuevo Importar debajo de la primera viñeta, 6 columnas, vacíos/0/fijos, validaciones y maqueta.

## Datos que pueden quedar viejos
- Estructura de `Rvapax` y plantilla PorNroCol — según el código al 2026-12-14.
