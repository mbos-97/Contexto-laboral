# Traducción del campo "Días Venc." en el ABM Cliente

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Encontrar la clave de traducción del campo "Días Venc." del ABM Cliente.

## Estado final
Terminado.

## Decisiones y por qué
- El ABM Cliente es la entidad `Agencia` (`AgenciaForm`, `AgenciaRow`); el campo "Días Venc." es la propiedad `Diasvenc` (decimal), con `DisplayNameFromTraduction(Value: "Días Venc.")`, `VisibleFromTraduction`, `DefaultValueFromTraduction` y `RequiredFromTraduction`. [código]
- Claves: `Db.Agencia.Diasvenc.DisplayName` (rótulo), `.Visible`, `.DefaultValue`, `.Required`. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene/Softur.Serene.Web/Modules/A_Maestros/Agencia/AgenciaForm.generated.cs` (línea ~277).

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
- Grep sobre todo el repo da timeout — usar `git grep` acotado por extensión.

## Riesgos
No aplica.

## Pendientes
No aplica.

## Cómo validar
Cargar la traducción `Db.Agencia.Diasvenc.DisplayName` y ver el rótulo en el ABM Cliente.

## Datos que pueden quedar viejos
- Último commit de Serenity revisado — ae62d87e89 (foto al 2026-12-14)
