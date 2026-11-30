# Instructivo: de dónde sale cada dato del itinerario de vouchers (Latitud Ushuaia)

- **Fecha:** 2026-11-26
- **Proyecto / cliente:** Latitud Ushuaia (código 05071)
- **Actualiza a:** No aplica (complementa [2026-10-19-itinerario-voucher-ai-latitud-ushuaia.md](2026-10-19-itinerario-voucher-ai-latitud-ushuaia.md) y [2026-11-25-pedido-textos-itinerario-ingles-latitud-ushuaia.md](2026-11-25-pedido-textos-itinerario-ingles-latitud-ushuaia.md))

## Objetivo
Armar un instructivo sencillo, con capturas, que indique qué campo de iTRAFFIC alimenta cada dato del itinerario de vouchers (IT: Vouchers) de Latitud.

## Estado final
Terminado. `Trabajo/Entregables/Instructivo - Origen de los datos del itinerario de vouchers - Latitud Ushuaia (marca Softur).docx` y `.pdf` (3 páginas, 5 figuras con referencias 1 a 8).

## Decisiones y por qué
- Mapeo del itinerario (`typeview=itxvoucher`) para servicios, confirmado cruzando la reserva OE6562 (id 54119) con el itinerario: [datos]
  - 1 Nombre del pasajero → Reserva › Encabezado › Pasajero.
  - 2 Fecha del día → In del ítem.
  - 3 Nombre del servicio (CATEGORÍA) → Descripción del ítem + nombre de la Cat/Reg (`Catego.Descripcio`, config `CATEGORIACONDESCRIPCION_IT`; PVDO = PRIVADO, REG = REGULAR). [código]
  - 4 Lugar de búsqueda → Información Operativa › Retira en (`det_rvao.Info1`).
  - 5 Hora aproximada → Hora del ítem (`det_rva.Hora`).
  - 6 Vuelo → Información Operativa › Datos llegada (`det_rvao.Vuelo1`).
  - 7 Número de pasajeros → Base Pax del ítem.
  - 8 Observaciones → Maestros › Servicios › Textgen "observaciones voucher itinerario" (`Textgen` SERVICIO código 68), por config `OBSERVACIONESITXITEM_05071`. Es del servicio, no de la reserva: sale en todas las reservas con ese servicio. [código] [datos]
- Hoteles: observaciones desde `Det_rvait.observacionesIt`; restricciones de salud desde Textgen RESERVA código 86 (config `TITULOLINEA8_05071` quita el prefijo "Health and Dietary restrictions:"). No se vieron en la reserva de ejemplo. [código]
- Renglón con dato vacío no aparece; los `***` de Info1/Vuelo1 no se muestran. [datos]
- Estructura: ficha, 01 itinerario (fig. 1), 02 tabla N° / dato / dónde se carga / captura, recuadro "Importante" (observaciones del maestro), 03 capturas (fig. 2 a 5), 04 A tener en cuenta. Sin "Próximos pasos". Nombre del pasajero enmascarado ("NOMBRE DEL PASAJERO"). [decisión]
- Capturas tomadas en el navegador integrado (la usuaria pidió liberar su Chrome). [decisión]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene/Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iDet_rvait_SelectBooking.sql` (SP del itinerario; bloques `ITVW`, `OBSERVACIONESITXITEM_05071`, `TITULOLINEA8_05071`, `TITULOLINEA6_DETRVAO.INFO2_05071`, `CATEGORIACONDESCRIPCION_IT`), `Softur.Serene/Softur.Serene.Web/Modules/E_Ventas/Det_rvao/Det_rvaoForm.generated.cs` (Vuelo1 = Datos llegada, Vuelo2 = Datos Salida, Info1 = Retira en, Info2 = Deja en), `Modules/E_Ventas/Det_rva/Det_rvaForm.generated.cs` (Hora), `Modules/A_Maestros/Servicio` (ruta `A_Maestros/Servicio`).
- Tablas: `det_rva`, `det_rvao`, `Det_rvait`, `Textgen` (SERVICIO 68, RESERVA 86), `Catego`, `config`.
- Paquete de marca: el del "Pedido de textos del itinerario en ingles - Latitud Ushuaia".

## Cambios hechos
- Se crearon el .docx y el .pdf del instructivo en `Entregables`.

## Errores y cómo se resolvieron
- `#edit/{id}` en la URL de Reserva no abre la reserva — filtrar por Código en la grilla.
- En PowerShell las variables no distinguen mayúsculas: `$B` (bordes) y `$b` (StringBuilder) eran la misma y el script crecía sin fin — usar nombres distintos. `CP` es alias de Copy-Item: no usarlo como nombre de función.
- El panel del navegador integrado era angosto (≈480 px) y las capturas salían ilegibles — la usuaria lo ensanchó (quedó 800 px).
- Render del PDF sin pdftoppm: script con `Windows.Data.Pdf` corriendo en `powershell.exe` 5.1.

## Riesgos
- Si cambian las configs `_05071` del SP, cambia el origen de Observaciones/restricciones. [hipótesis]

## Pendientes
No aplica.

## Cómo validar
1. Abrir el .pdf: 3 páginas, fig. 1 con círculos 1 a 8 y tabla del punto 02 con los mismos números.
2. Cargar un dato en un ítem de prueba (p. ej. Retira en) y verificar que aparece en el IT: Vouchers.

## Datos que pueden quedar viejos
- Reserva de ejemplo — OE6562 (id 54119), servicios 18 al 21/11/2026 — (foto al 2026-11-26)
- Servicio con observaciones de prueba — TRANSFER IN, código 261 — (foto al 2026-11-26)
