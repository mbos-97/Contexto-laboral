# Código internacional del hotel (tabla de Prestadores)

## Objetivo
Saber en qué tabla de proveedores/hoteles se guarda el código internacional del hotel.

## Estado final
Respondido. El código internacional está en la tabla **`Provedor`** (entidad "Prestadores"), columna **`Abrev`** (varchar 15). En pantalla: Prestadores › solapa Generales › "Cód. Internacional". Es único (se valida antes de grabar). `[código]`

## Decisiones y por qué
No aplica.

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Model/Modules/A_Maestros/Entities/ProvedorRow.generated.cs` (tabla `Provedor`, `[DisplayName("Codigointernacional"), Column("Abrev"), Size(15)]`).
- `Softur.Serene.Web/Modules/A_Maestros/Provedor/ProvedorForm.generated.cs` (label "Cód. Internacional", `Unique(CheckBeforeSave = true)`).
- `Softur.Serene.Generator/A_Maestros/Entities/Provedor.xml`.
- Ojo: `Abrev_provedor` es otra columna (abreviatura del prestador, 30), no el código internacional.

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
El label sale de traducciones (`DisplayNameFromTraduction`): en algún cliente podría verse con otro nombre.

## Pendientes
No aplica.

## Cómo validar
`SELECT Abrev, * FROM Provedor WHERE ...` o abrir el prestador en Prestadores y ver "Cód. Internacional".

## Datos que pueden quedar viejos
Nombre del label en pantalla (configurable por traducción).
