# Tarea técnica: reporte "Cupos Servicios" en Ficha Operativa (Marpatag)

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** Marpatag
- **Actualiza a:** [2026-12-07-maqueta-cupos-servicios-filtro-catamaran.md](2026-12-07-maqueta-cupos-servicios-filtro-catamaran.md)

## Objetivo
Redactar para desarrollo la tarea técnica del nuevo reporte "Cupos Servicios" (Receptivo › Ficha Operativa › botón Cupos), con la maqueta.

## Estado final
Terminado. Vigente: `Entregables/Tarea tecnica - Reporte Cupos Servicios - Marpatag (marca Softur) v2.docx` (**1 hoja**: una viñeta por columna con la captura recortada debajo, maqueta al final). La versión sin "v2" (3 páginas) quedó superada; no se pudo sobrescribir porque estaba abierta. Maquetas PNG actualizadas con Total ADU / Total CHD en lugar de Total pasajeros.

## Decisiones y por qué
- Columnas pedidas por la usuaria: Fecha (filtro Entre Fechas de la ficha), Servicio (Descripción del servicio), Catamarán (Cod. Proveedor del servicio), Total ADU, Total CHD, Cupos disponibles (Servicios › Cupos). [decisión]
- Una línea por fecha + servicio; si hay varios bloqueos (categorías) el mismo día, se suman. [decisión]
- Filtros de texto libre en Servicio y Catamarán; descarga Excel (existe) y PDF (nuevo); descargas respetan los filtros. [decisión]
- Nuevo tipo en el combo Tipo: alta `parame` `CUTI` con retorno nuevo (sin fijar número), programado en `IFO_Get_CuposServ` sobre la base del tipo 01. [decisión]
- La usuaria pidió reducir a 1 hoja (máx. 2), capturas debajo de cada indicación y maqueta al final; se quitaron tabla, secciones y recuadro de control. [decisión]
- Infantes no se muestran en columnas; el disponible se calcula igual que el tipo 01 (descuenta todo `cantiphab`). [hipótesis] a confirmar con desarrollo si INF consume cupo.

## Archivos, tablas y objetos relevantes (Softur.Serenity) [código]
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/IFO_Get_CuposServ.sql`: parámetros `@FechaDesde`, `@FechaHasta`, `@Filtros`, `@Tipo` (CUTI); tipo 01 ≈ línea 339 (`Bloserv.con_hab` − suma `det_rvah.cantiphab` de `det_rva` con `cod_serv`, `in_` = fecha, `categocupo`, sin estados `STSC`). Tipos usados: 01–08, S8, S9, 60, 61, 70–72, 75–77, 80–87.
- `Softur.Serene.Web/Modules/J_Receptivo/CuposServicios/CuposServiciosDialog.ts` (combo Type desde `parame` CUTI, grilla `XMlViewWidget`, botón Excel → `J_Receptivo/CuposServicios/ListExcel`; no hay PDF).
- `Modules/J_Receptivo/FichaOperativa/FichaOperativaGrid.ts`: `mostrarDialogCupos()` (~línea 2048) pasa FechaDesde/FechaHasta del filtro "Entre Fechas" y `Filtros`; filtro de cabecera `slick-header-input` con placeholder 🔍 (~línea 217).
- `Modules/N_Varios/ImportFile/XMlViewWidget.ts`: grilla genérica sin filtros por columna.
- Tipo de pax en `det_rvah.idtippax`: '00000000001' ADU, '00000000002' CHD, '00000000003' INF.
- Proveedor del servicio: `servicio.cod_prov` → `provedor.nombre` ("Cod. Proveedor" en la pantalla).

## Cambios hechos
- Word armado con PowerShell sobre el paquete de "Alta Itinerario de vouchers - Marpatag (marca Softur) - con capturas.docx" (banda logo, Ttulo/Ttulo2, tabla negra 191917, recuadro F0ECE5 con borde E66B24). Script en el scratchpad (no persistente). Vista previa: Word COM → PDF → PNG con WinRT.

## Riesgos
- Datos de la maqueta y nombres de catamarán ficticios.

## Pendientes
No aplica.

## Cómo validar
- Abrir el .docx: 3 páginas, 4 secciones, 5 figuras.

## Datos que pueden quedar viejos
- Lista de tipos CUTI usados (foto al 2026-12-07).
