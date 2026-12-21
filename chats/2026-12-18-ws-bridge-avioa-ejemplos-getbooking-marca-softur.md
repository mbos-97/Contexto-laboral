# Ejemplos WS Bridge Avioa (getBookingList y getBooking) pasados a la marca Softur

- **Fecha:** 2026-12-18
- **Proyecto / cliente:** Avioa Operador Mayorista — WebService Bridge de iTRAFFIC
- **Actualiza a:** No aplica. Usa como molde [2026-11-03-set-pruebas-ws-bridge-avioa-marca-softur.md](2026-11-03-set-pruebas-ws-bridge-avioa-marca-softur.md)

## Objetivo
Pasar `Downloads/WSBridge_Avioa_getBooking_Ejemplos.docx` (ejemplos RQ/RS contra producción) a la marca Softur.

## Estado final
Terminado: `Entregables/WSBridge Avioa - getBookingList y getBooking - Ejemplos (marca Softur).docx` (+ `.pdf`), 9 páginas. Revisado página por página.

## Decisiones y por qué
- Sólo formato: texto leído por programa y volcado tal cual; se comparó carácter por carácter contra el original (idéntico). `[decisión]` (regla vigente)
- Sin página de portada aparte: banda Tinta con logo, título en DM Serif Display y subtítulo en Naranja, y el contenido empieza en la misma página. No se agregaron versión, fecha, "Uso confidencial" ni banda del cliente porque el original no los tiene. `[decisión]` (criterio propio)
- Bloques de código (párrafos Consolas sombreados) → un recuadro Arena con borde izquierdo Naranja por bloque, Consolas 7,5 pt como el original. Tablas con encabezado Tinta y filas alternas Marfil; se respeta Consolas donde el original lo usaba. Se mantiene el salto de página antes de "3. getBooking". `[decisión]`
- El pie de marca reemplaza al "Página N" del original. `[decisión]`

## Archivos, tablas y objetos relevantes
- Origen: `C:\Users\mbos\Downloads\WSBridge_Avioa_getBooking_Ejemplos.docx` (sin tocar).
- Molde: `Entregables/Set de Pruebas WS Bridge Avioa (marca Softur).docx` (estilos, fuentes, logo, encabezado y pie).
- Softur.Serenity: no se consultó (sólo formato).

## Cambios hechos
- Se creó el .docx y el .pdf (generador en scratchpad, no persiste: `gen.ps1`).

## Errores y cómo se resolvieron
- Las celdas salían en negrita: el original marca `<w:b w:val="false"/>` explícito; al detectar negrita hay que ignorar `val="false"/"0"`.
- "Summary/@BackOfficeBookingNumber" se cortaba: la primera columna de tablas de 2 columnas se ensancha según la palabra más larga.

## Riesgos
- El documento muestra datos reales de producción (nombres de pasajeros y vendedores, endpoint y usuario del WS; la clave está enmascarada). `[datos]`

## Pendientes
No aplica.

## Cómo validar
Abrir el PDF: 9 páginas; la sección 4 queda sola en la última página.

## Datos que pueden quedar viejos
- Ejemplo de getBookingList (09–12/2026) con 4.574 reservas (foto al 2026-12-18).
