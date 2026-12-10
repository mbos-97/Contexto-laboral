# Plantilla de importación de contactos a Google

- **Fecha:** 2026-12-10
- **Proyecto / cliente:** Interno (contactos de agencias clientes)
- **Actualiza a:** No aplica

## Objetivo
Completar la plantilla "Google Contacts Import Template" con 30 correos de agencias para importarlos a Google Contacts.

## Estado final
Terminado. Excel y CSV generados en `Entregables`.

## Decisiones y por qué
- Etiqueta de mail "Work" y empresa deducida del dominio — para agrupar por agencia. [decisión]
- Nombre/apellido sólo cuando el usuario del mail lo deja claro; buzones genéricos con el rol como nombre. [decisión]
- Correos pasados a minúsculas. [decisión]
- Se generó además un CSV porque Google Contacts sólo importa CSV/vCard. [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/Contactos Google - importacion.xlsx` y `.csv`. No se consultó Softur.Serenity.

## Cambios hechos
Creación de los dos archivos.

## Errores y cómo se resolvieron
- No hay Python en el equipo — se armó el xlsx con PowerShell editando el XML de la plantilla.

## Riesgos
- Un correo de Hover Tours tiene dominio "hovertous.com" (posible error de tipeo); se dejó como vino.

## Pendientes
- [ ] Confirmar el dominio de ese correo — usuario.

## Cómo validar
Importar el CSV en contacts.google.com > Importar y verificar 30 contactos.

## Datos que pueden quedar viejos
- Cantidad de contactos — 30 — (foto al 2026-12-10)
