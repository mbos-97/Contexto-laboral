# Propuesta comercial modelo: migración TRAFFIC a iTRAFFIC (Buenos Aires Educando)

- **Fecha:** 2026-12-18
- **Proyecto / cliente:** Migración de clientes TRAFFIC a iTRAFFIC — primer cliente: Buenos Aires Educando
- **Actualiza a:** No aplica

## Objetivo
Armar un formato de presupuesto para migrar clientes de TRAFFIC a iTRAFFIC, tomando como modelo la propuesta de 100% Patagonia.

## Estado final
Completo: Word y PDF de 6 páginas en Entregables. Sirve de plantilla para los próximos clientes de migración (cambiar nombre en portada y en Objetivo).

## Decisiones y por qué
- Instalación sólo en hosting; implementación express de 20 hs y capacitación de 20 hs incluidas; incluye migración de base de datos y reparametrización acorde a las nuevas funcionalidades. Setup USD 1.200, soporte USD 300 mensual, sin IVA. [decisión]
- No se detallan funcionalidades: se quitó la sección "Funcionalidades Incluidas". [decisión]
- Se quitó "Requerimientos Técnicos" (servidor del cliente), porque se instala en hosting. [hipótesis]
- El párrafo del modelo "Softur no realiza procesos de hosting" se reemplazó por uno neutro sobre modalidad hosting y confidencialidad; no se dice quién provee el hosting ni quién hace el backup. [hipótesis]
- Se mantuvo del modelo: 120 días para usar las horas, Hypercare de 7 días, soporte desde los 30 días de la firma, forma de pago 30% anticipo (USD 360) + 6 cuotas (USD 140). [hipótesis]
- No se mencionan licencias (cantidad) porque no se informaron. [datos]

## Archivos, tablas y objetos relevantes
- Modelo: `Desktop/CLIENTES/100% PATAGONIA/Propuesta_Comercial_100% PATAGONIA.docx` (adentro el cliente figura como IT TRAVEL SERVICES).
- Entregables: `Propuesta comercial - Migración TRAFFIC a iTRAFFIC - Buenos Aires Educando.docx` y `.pdf`.
- Softur.Serenity: no se consultó (no se describen procesos ni funcionalidades).

## Cambios hechos
- Portada: "— MIGRACIÓN TRAFFIC A iTRAFFIC —", 18/12/26, válida hasta 18/01/27, banda BUENOS AIRES EDUCANDO.
- Proceso: filas 4 "Instalación y migración", 5 "Implementación express" (20 hs, reparametrización), 6 "Capacitación" (20 hs online).
- Inversión: columna "Soporte mensual (USD)"; Inversión y Forma de pago en la misma página; letra de las tablas unificada a 9,5 pt.
- Armado con PowerShell (XmlDocument sobre el docx del modelo, empaquetado con System.IO.Compression) y PDF con Word por COM (`SaveAs2`, 17).

## Errores y cómo se resolvieron
- Ninguno.

## Riesgos
- Si el hosting lo provee Softur y tiene costo, no figura en la propuesta. [hipótesis]
- Forma de pago y plazo de 120 días heredados del modelo, no confirmados para migraciones. [hipótesis]

## Pendientes
- [ ] Confirmar quién provee el hosting y si el abono de USD 300 lo incluye — usuaria.
- [ ] Confirmar forma de pago (30% + 6 cuotas) para migraciones — usuaria.

## Cómo validar
Abrir el PDF: 6 páginas; Inversión con USD 1.200 / 300 y Forma de pago en la página 6.

## Datos que pueden quedar viejos
- Setup USD 1.200, soporte USD 300, sin IVA — (foto al 2026-12-18)
