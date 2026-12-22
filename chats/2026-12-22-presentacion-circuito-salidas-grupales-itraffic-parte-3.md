# Presentación: circuito de salidas grupales en iTRAFFIC (parte 3, con capturas reales)

- **Fecha:** 2026-12-22
- **Proyecto / cliente:** Softur, material comercial (base para demos)
- **Actualiza a:** [2026-12-22-presentacion-circuito-salidas-grupales-itraffic-parte-2.md](2026-12-22-presentacion-circuito-salidas-grupales-itraffic-parte-2.md)

## Objetivo
Reemplazar las pantallas ilustrativas por las capturas de la usuaria y pasar los reportes a un formato genérico.

## Estado final
v3 terminada: 8 páginas, marca Softur. Falta la revisión de la usuaria.

## Decisiones y por qué
- Los reportes se muestran como listados estáticos, sin gráficos ni indicadores: así son en iTRAFFIC. `[decisión]`
- La captura de la salida se usa por partes (fechas, tarifas y productos, solapas) porque la pantalla completa dice "Contrato" y muestra campos que la usuaria había tachado. `[decisión]`
- En la captura de autogestión se cambiaron los valores de las dos cuotas (los de prueba no cerraban: cobrado negativo, cuota 0) y se quitó "Mensajes" del menú. A validar por la usuaria. `[hipótesis]`

## Archivos, tablas y objetos relevantes
- Entregable: `Entregables/Presentacion - Circuito Salidas Grupales iTRAFFIC (marca Softur) v3.pdf`.
- `Z_Reportes/Reserva_List_Grupos` y `Z_Reportes/SaldoCliente_List`: exportan a Excel y PDF. `[código]`
- La ficha de inscripción web y la autogestión existen y funcionan en un entorno de prueba (capturas de la usuaria). `[datos]`

## Cambios hechos
- PDF v3 nuevo; v1 y v2 quedan sin cambios.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- En la demo en vivo la pantalla de la salida dice "Contrato" y "Colegio"; los rótulos de campos salen de traducciones, el título y las solapas no se verificaron. `[código]`

## Pendientes
- [ ] Validar la v3 y los valores de la captura de autogestión (usuaria).
- [ ] Opcional: capturas de planes, incrementos, cupos, rooming y reportes (usuaria).

## Cómo validar
Comparar cada captura del PDF con la pantalla original.

## Datos que pueden quedar viejos
No aplica.
