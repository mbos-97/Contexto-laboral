# Logo de Tolkeyen en PNG con fondo transparente

- **Fecha:** 2026-12-23
- **Proyecto / cliente:** Tolkeyen Patagonia Turismo
- **Actualiza a:** No aplica

## Objetivo
Pasar el logo (JPG con fondo blanco) a PNG con fondo transparente.

## Estado final
Terminado.

## Decisiones y por qué
- Se calculó la transparencia de cada píxel a partir de los tres colores del logo, para que no quede borde blanco sobre fondos de color. [datos]

## Archivos, tablas y objetos relevantes
- `Entregables/Logo Tolkeyen Patagonia Turismo (fondo transparente).png` (1920×695).
- Colores medidos en el logo: azul `#1A4D86`, celeste `#6091CC`, rojo `#ED1B24`. [datos]
- Softur.Serenity: no se consultó.

## Cambios hechos
Se creó el PNG.

## Errores y cómo se resolvieron
- No hay Python en la PC: se procesó con PowerShell y System.Drawing.

## Riesgos
- Sobre fondos azules u oscuros el texto azul pierde contraste; ahí hace falta una versión en blanco.

## Pendientes
No aplica.

## Cómo validar
Colocar el PNG sobre un fondo de color: no debe verse recuadro ni borde blanco.

## Datos que pueden quedar viejos
No aplica.
