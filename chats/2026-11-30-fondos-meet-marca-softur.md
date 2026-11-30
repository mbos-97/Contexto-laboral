# Fondos de Google Meet con marca Softur

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Softur — comunicación interna (toda la empresa)
- **Actualiza a:** No aplica

## Objetivo
Proponer opciones de imagen de fondo para las videollamadas (Meet) que pueda usar toda la empresa, con la identidad de marca Softur.

## Estado final
Terminado (a elegir). Se generaron 4 opciones PNG 1920×1080 en `Entregables/Fondos Meet (marca Softur)/`:
1. **Tinta** — fondo oscuro, logo arriba a la izquierda, línea naranja + "TECNOLOGÍA CON EXPERIENCIA EN TURISMO" + "Detrás de cada viaje, una gestión que funciona." abajo, softur.com.ar abajo a la derecha.
2. **Marfil** — fondo claro, pestaña Tinta arriba a la izquierda con el logo, frase "Experiencia que se ve. Claridad que se usa." abajo.
3. **Productos** — fondo Arena, columna Tinta a la derecha con logo e iTRAFFIC / Clavis / Pupil (Operación turística / Canal online / Turismo estudiantil).
4. **Franja** — fondo Marfil con retícula suave en los laterales y un cuadrado naranja, banda Tinta inferior con logo y frase.

## Decisiones y por qué
- Lienzo 1920×1080 y margen 96 px, como pide el manual para 16:9 (pág. 23 "La marca fuera de la web"). `[datos]`
- El logo se usa sólo como el PNG original sobre Tinta (pág. 4: no se redibuja, no hay versión negativa aprobada). En los fondos claros el logo va dentro de un bloque Tinta. `[datos]`
- Centro libre: la persona tapa el centro y la parte baja central; logo y textos van en bordes y esquinas. `[decisión]`
- Frases tomadas del manual: "Tecnología con experiencia en turismo", "Detrás de cada viaje, una gestión que funciona.", "Experiencia que se ve. Claridad que se usa." `[datos]`
- Naranja sólo como señal (línea, cuadrado), no como fondo. `[datos]`

## Archivos, tablas y objetos relevantes
- Logo: `word/media/image1.png` de `Entregables/Circuito sugerido para empresas receptivas (marca Softur).docx` (990×396, fondo exacto `#191917`, logo con margen ≈ H/2 incluido).
- Manual: `Descargas/manual-softur (2) (2).pdf`, páginas 4 y 23.
- Generador: script PowerShell 7 con `System.Drawing` (`fondos.ps1` en el scratchpad de la sesión); fuentes DM Sans / DM Serif Display desde la caché CloudFonts de Office.
- No se consultó Softur.Serenity (tarea de marca, no de sistema).

## Errores y cómo se resolvieron
- Una función llamada `Measure` chocaba con el alias de `Measure-Object` en PowerShell; se renombró a `Get-TextSize`.

## Riesgos
- El logo es un PNG de baja resolución (no vectorial); a 1920×1080 se ve bien porque se usa reducido, pero no sirve para cartelería. `[datos]`
- En Meet la vista propia aparece espejada (los textos se ven al revés sólo para quien habla; los demás los ven bien). `[hipótesis]`
- El manual es "Propuesta 1.0.0": conviene aprobación de marca antes de distribuir a toda la empresa. `[hipótesis]`

## Pendientes
- [ ] Que la usuaria elija opción y, si quiere, variantes (por ejemplo con nombre y puesto de cada persona).

## Cómo validar
1. Meet › Aplicar efectos visuales › Fondos › subir el PNG y verificar que el logo no quede tapado.

## Datos que pueden quedar viejos
- Manual de marca v1.0.0 propuesta — (foto al 2026-11-30)
