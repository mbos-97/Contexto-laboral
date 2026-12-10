# Reporte "Contrato Firma" (Grupos) — confirmación del template

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Funtour
- **Actualiza a:** [2026-12-01-contrato-firma-funtour-ejemplo-anonimizado.md](2026-12-01-contrato-firma-funtour-ejemplo-anonimizado.md)

## Objetivo
Confirmar en el sistema del cliente qué template usa "Contrato Firma".

## Estado final
Terminado. Confirmado en iTRAFFIC Funtour (M_Estudiantil > Contrato, botón "Contrato Grupo"): el ítem "Contrato Firma" tiene `key="CONTRAFAMILIAR"` y `tipo="Softur.Serene.Reports.DinamicReportFomDb"`. El ejemplo HTML/PDF de Entregables sale del template correcto.

## Decisiones y por qué
- No aplica

## Archivos, tablas y objetos relevantes
- Pantalla `M_Estudiantil/Contrato`, diálogo del contrato, menú "Contrato Grupo". [datos]
- Template `Modules/Reports/Templates/CONTRAFAMILIAR.cshtml`. [código]

## Cambios hechos
Ninguno en el sistema (solo lectura). También se generó el PDF del ejemplo en Entregables.

## Errores y cómo se resolvieron
- No aplica

## Riesgos
- No aplica

## Pendientes
- No aplica

## Cómo validar
Abrir un contrato, desplegar "Contrato Grupo" e inspeccionar el atributo `key` de "Contrato Firma".

## Datos que pueden quedar viejos
- Mapeo Contrato Firma → CONTRAFAMILIAR — (foto al 2026-12-01)
