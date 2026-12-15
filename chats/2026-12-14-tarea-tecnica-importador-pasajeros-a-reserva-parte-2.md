# Tarea técnica: importador de pasajeros a reserva — parte 2 (nacionalidad obligatoria)

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur / iTRAFFIC — desarrollo
- **Actualiza a:** [2026-12-14-tarea-tecnica-importador-pasajeros-a-reserva.md](2026-12-14-tarea-tecnica-importador-pasajeros-a-reserva.md)

## Objetivo
Sumar la nacionalidad como columna obligatoria; la usuaria pidió la tarea en el chat, sin documento.

## Estado final
Terminado: tarea entregada en el chat. El .docx/.pdf de Entregables quedó sin la nacionalidad (no se regeneró).

## Decisiones y por qué
- Nacionalidad obligatoria, columna 7 → `Pasajero.Nacion` (varchar 3) con el código de país de Maestros › Países (`Paises.Codigo`, lookup `A_Maestros.PaisesTable`); validar que exista. En el ABM de pasajero ya es obligatoria (`PasajeroForm`: `RequiredFromTraduction(true)`). `[código]` `[decisión]`
- La usuaria prefiere recibir esta tarea en el chat, no en documento. `[decisión]`

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Web/Modules/E_Ventas/Pasajero/PasajeroForm.generated.cs`, `Softur.Serene.Web/Modules/A_Maestros/Paises/PaisesTableLookup.cs`, `Softur.Serene.Model/Modules/E_Ventas/Entities/PasajeroRow.generated.cs`. `[código]`

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- El archivo debe traer el código del país tal como está en Países (no el nombre). `[hipótesis]`

## Pendientes
- [ ] Definir si se reutiliza el pasajero existente por documento y si se valida edad vs tipo de pax.

## Cómo validar
Revisar que la tarea liste 7 columnas obligatorias con nacionalidad validada contra Países.

## Datos que pueden quedar viejos
No aplica.
