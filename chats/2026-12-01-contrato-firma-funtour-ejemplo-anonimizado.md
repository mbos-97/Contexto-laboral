# Reporte "Contrato Firma" (Grupos) — ejemplo HTML con datos ficticios

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Funtour (origen del reporte); ejemplo para mostrar a otro cliente
- **Actualiza a:** No aplica

## Objetivo
Ubicar el reporte "Contrato Firma" del botón "Contrato Grupo" en Grupos y armar el HTML que emite, con datos ficticios, para mandarlo a otro cliente sin exponer datos reales.

## Estado final
Terminado. HTML en `Entregables/Contrato Firma - ejemplo con datos ficticios.html`, con el logo Softur embebido (base64) y sin datos de Funtour.

## Decisiones y por qué
- Se armó desde el template del repo y no desde el reporte emitido: la pestaña de Funtour no estaba accesible (ni en el navegador integrado ni en Chrome) y el logo del cliente no está en el repo. [código]
- El usuario pidió logo Softur, mail info@softur.com.ar y CUIT 30303030 en lugar de los datos de Funtour (nombre, dirección, RUT y mail de la empresa). [decisión]
- Se mantuvieron las comillas que el template pone alrededor de los valores (Colegio, Curso, etc.), así el ejemplo sale igual que el reporte real. [código]

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Web/Modules/Reports/Templates/CONTRAFAMILIAR.cshtml`: template del contrato grupal de Funtour con el bloque "Contrato Firmado y Aceptado por". Variables de `ReportDinamicFromDbModel.Data`: nrocontrato, fechacontrato, destino, colegio, curso, CiudadColegio, comunas, Region, anio, mesDia, cantpax, duracion, liberados, precioxpax, FIRMANTE, rutanro, fecha, hora, Domicilio, tel, correo, relaciongrupo, condicion. [código]
- Ruta registrada en `Common/Imports/MVC/MVC.cs` (constante `CONTRAFAMILIAR`). Qué ítem del menú usa cada template se define en la base, no en el código: que "Contrato Firma" sea CONTRAFAMILIAR es una deducción por el contenido. [código]
- Logo del reporte: `~/Modules/Reports/LOGO GRIS.PNG`, archivo por cliente que no está en el repo. [código]
- Estilos: `Content/site/report.style.css` (inlined en el HTML). [código]

## Cambios hechos
- Se creó el HTML de ejemplo en Entregables. Script de armado en el scratchpad (temporal).

## Errores y cómo se resolvieron
- No se veía la pestaña de Funtour — el navegador integrado no tenía ninguna y Chrome no tenía grupo de la sesión — se armó desde el template.

## Riesgos
- Si en la base "Contrato Firma" apunta a otro template, el ejemplo no coincidiría con lo que emite el sistema.

## Pendientes
- No aplica

## Cómo validar
Abrir el HTML en el navegador. Buscar "funtour", "Andres Bello" o "77.139": no tiene que aparecer nada.

## Datos que pueden quedar viejos
- Template CONTRAFAMILIAR.cshtml de 341 líneas — (foto al 2026-12-01)
