# Alta de integración con WhatsApp: capturas de Meta con datos de Softur en lugar de Caracol

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Caracol (código 00325) — iTRAFFIC, integración con WhatsApp
- **Actualiza a:** [2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta-parte-2.md](2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta-parte-2.md)

## Objetivo
Que en las capturas del alta no se vea el nombre ni los datos de Caracol, reemplazándolos por los de Softur.

## Estado final
PDF actualizado en `Trabajo/Entregables/Alta integracion WhatsApp - Caracol (marca Softur).pdf` (9 páginas). El .docx no se pudo reemplazar porque la usuaria lo tenía abierto en Word; la versión nueva quedó en el scratchpad de la sesión (`out/Alta.docx`) para copiarla cuando se cierre.

## Decisiones y por qué
- En "Información del negocio" se reemplazaron logo, nombre, identificador, nombre legal, dirección, teléfono, sitio e identificación fiscal por los de Softur: Softur SA, identificador 143226466584092 y SOFTUR S.A. (tomados de la captura de Softur del alta original); Achala 3527, CABA C1437IZA, +54 11 4912 2912 y www.softur.com.ar (del pie de marca); "Sin identificación fiscal". [decisión]
- En "Invitar a personas" el texto dice "portfolio comercial Softur SA". [decisión]
- La portada sigue con "Cliente: Caracol" y código 00325, y el nombre del archivo también (el pedido se entendió como las capturas). [hipótesis]

## Archivos, tablas y objetos relevantes
- Scratchpad: `replace.ps1` (tapa con blanco y escribe en Segoe UI 14,5 px, guardado con BOM UTF-8 para que PowerShell 5.1 respete los acentos).

## Errores y cómo se resolvieron
- Acentos rotos ("identificaciÃ³n") — el .ps1 sin BOM se leía como ANSI en PowerShell 5.1 — guardar con BOM UTF-8.
- No se pudo sobrescribir el .docx — estaba abierto en Word (proceso de la usuaria) — no se cerró Word; se generó en el scratchpad.

## Riesgos
- Si la usuaria entrega el .docx viejo, todavía muestra los datos de Caracol en las capturas. [datos]

## Pendientes
- [x] Copiar `out/Alta.docx` sobre el .docx de Entregables cuando se cierre Word — hecho el mismo día, después de que la usuaria cerró Word.

## Cómo validar
Abrir el PDF: páginas 2 y 3 muestran "Softur SA" en Información del negocio e Invitar a personas; no aparece "Caracol" ni "CIA LATINA" en ninguna captura.

## Datos que pueden quedar viejos
No aplica.
