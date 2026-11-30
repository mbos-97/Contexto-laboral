# Propuesta de requerimientos Marpatag v3: itinerario dinámico, reporte de facturas, cupos, alerta por correo y 30% de descuento

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Softur — iTRAFFIC, cliente Marpatag
- **Actualiza a:** [2026-11-13-propuesta-requerimientos-marpatag-forma-de-pago.md](2026-11-13-propuesta-requerimientos-marpatag-forma-de-pago.md) y [2026-11-13-propuesta-requerimientos-marpatag-sin-proximo-paso.md](2026-11-13-propuesta-requerimientos-marpatag-sin-proximo-paso.md)

## Objetivo
Reformular la propuesta v2 (con notas de borrador de la usuaria) con los cambios de alcance y precio.

## Estado final
Terminado, 4 páginas. Vigente: `Trabajo/Entregables/Propuesta de requerimientos - Marpatag (marca Softur) v3.docx` y `.pdf`.

## Decisiones y por qué
- **01 (357537) → "Formato itinerario dinámico"**: en lugar de modificar y duplicar el voucher estático, formato itinerario dinámico según el modelo `Entregables/ITVW-rva-RA3741-2026.11.20-DESTINOS_I.pdf` (carta de bienvenida, itinerario por día, contacto, recomendaciones). Sólo **español e inglés**. Personalización alcanzada: logo, tipografía, colores, datos de la empresa, datos de los servicios a mostrar y textos fijos; ningún otro cambio. **Valor real USD 950, se toma USD 350 como gratificación especial** (en la tabla: USD 950 tachado + USD 350). `[decisión]`
- **03 (358619) → "Reporte de facturas con reservas y servicios"**: una línea por factura; si es múltiple, reservas asociadas y servicios de cada reserva. Se pide a Marpatag que envíe cómo se imagina el documento. Se mantuvo la captura de Facturas de Ventas que puso la usuaria, como "Referencia: grilla actual". USD 420. `[decisión]`
- **05 Reporte de cupos**: la referencia es la maqueta "Nuevo Cupos Servicios" de la usuaria (filtro Tipo; Fecha, Servicio, Total pasajeros, Cupos disponibles; Excel). Se quitó "Ficha Operativa / período / códigos de reserva". USD 500. `[decisión]`
- **06 (358356) → "Alerta de poca disponibilidad por correo"**: aviso por correo, no en la carga de la reserva. USD 350. `[decisión]`
- Plazo sin cambios (30 a 45 días desde el ingreso del anticipo). Subtotal USD 2.370, **descuento especial 30% (− USD 711), total USD 1.659 sin IVA**; forma de pago se mantiene 60/40: **USD 995,40 / USD 663,60**. `[decisión]`

## Archivos, tablas y objetos relevantes
- Base: `Downloads/Propuesta de requerimientos - Marpatag (marca Softur) v2.docx` (idéntica a la de Entregables, con las notas de la usuaria en los títulos y las capturas de Facturas de Ventas y Cupos Servicios).
- Softur.Serenity: no se consultó (cambios comerciales y de redacción).

## Cambios hechos
- Script PowerShell 7 (`pwsh`) que edita `word/document.xml` por reemplazo de párrafos/filas y rearma el zip; PDF por COM de Word; páginas a PNG con `Windows.Data.Pdf` (PowerShell 5.1) para revisar el render.

## Errores y cómo se resolvieron
- Scripts con acentos escritos desde bash (UTF-8 sin BOM): correrlos con `pwsh`, no con `powershell.exe` 5.1.

## Riesgos
- La captura de Facturas de Ventas puede leerse como el diseño final del reporte 03; está rotulada como referencia. `[hipótesis]`

## Pendientes
- [ ] Enviar la v3 a Marpatag y pedirle el modelo del reporte de facturas — usuaria.

## Cómo validar
PDF v3: portada con títulos nuevos y fecha 20/11/2026; página 4 con USD 950 tachado, subtotal 2.370, descuento − 711, total 1.659, anticipo 995,40 y saldo 663,60.

## Datos que pueden quedar viejos
- Montos y descuento — (foto al 2026-11-20)
