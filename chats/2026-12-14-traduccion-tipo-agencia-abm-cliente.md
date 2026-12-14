# Traducción del campo "Tipo Agencia" en el ABM Cliente

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur / iTRAFFIC (base propia de clientes Softur)
- **Actualiza a:** [chats/2026-12-14-traduccion-dias-venc-abm-cliente.md](2026-12-14-traduccion-dias-venc-abm-cliente.md)

## Objetivo
Encontrar la clave de traducción del campo rotulado "Tipo Agencia" del ABM Cliente.

## Estado final
Terminado.

## Decisiones y por qué
- "Tipo Agencia" es el campo `Estado_civ` (rótulo original "Estado Civil"), renombrado por traducción; por eso guarda valores como "SOLTERO". Clave: `Db.Agencia.Estado_civ.DisplayName`. [código]
- En la misma pantalla hay otros campos renombrados (por el orden en `AgenciaForm.generated.cs`): Cantidad de Licencias = `Hijos`, Control terminales = `Can_vdores`, Observaciones = `Resolucion`, Aniversario Empresa = `Ocupacion`; "Cliente TUAITI" = `Diasvenc` (ex "Días Venc."). [código] [hipótesis: deducido por posición]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene/Softur.Serene.Web/Modules/A_Maestros/Agencia/AgenciaForm.generated.cs` (líneas ~230–292).

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
No aplica.

## Pendientes
No aplica.

## Cómo validar
Cambiar `Db.Agencia.Estado_civ.DisplayName` y verificar que cambia el rótulo "Tipo Agencia".

## Datos que pueden quedar viejos
No aplica.
