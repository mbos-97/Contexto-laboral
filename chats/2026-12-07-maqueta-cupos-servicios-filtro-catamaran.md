# Maqueta "Nuevo Cupos Servicios": filtros de texto en Servicio y Catamarán, columna Catamarán y descarga XLS/PDF (Marpatag)

- **Fecha:** 2026-12-07
- **Proyecto / cliente:** Marpatag
- **Actualiza a:** [2026-11-18-maqueta-cupos-servicios-resumido.md](2026-11-18-maqueta-cupos-servicios-resumido.md)

## Objetivo
Retomar la maqueta resumida de cupos y sumarle un filtro sobre "Servicio" y una columna nueva "Catamarán".

## Estado final
Terminado. Dos imágenes en `Entregables/`:
- `Maqueta Cupos Servicios - filtro y catamaran.png` (filtro vacío, 8 líneas).
- `Maqueta Cupos Servicios - filtrado por servicio.png` (escrito "spirit", 4 líneas).

## Decisiones y por qué
- El filtro es de **texto libre** (pedido de la usuaria), como en la grilla de Ficha Operativa: una caja debajo del título de la columna con la lupa 🔍 como placeholder. [decisión] [código]
- Columna Catamarán entre Servicio y Total pasajeros. Nombres ficticios: CATAMARÁN BOREAL (Glaciares Gourmet) y CATAMARÁN AURORA (Spirit). [decisión]
- Mismos números y fechas que la maqueta del 18/11. [decisión]
- Segunda vuelta (mismo día): mismo filtro de texto libre en Catamarán y botones de descarga Excel y PDF en la barra superior. [decisión]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Softur.Serene.Web/Modules/J_Receptivo/FichaOperativa/FichaOperativaGrid.ts` (filtro de cabecera `slick-header-input` con placeholder 🔍, línea ~217).

## Cambios hechos
- HTML armado con bash y exportado con Edge headless (`--window-size=1000,640`). En esta máquina no hay Python ni Node.

## Riesgos
- Los nombres de catamarán y los números son ficticios.

## Pendientes
No aplica.

## Cómo validar
- Abrir los dos PNG.

## Datos que pueden quedar viejos
No aplica.
