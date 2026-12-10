# Reservas sin vendedor con el filtro por usuario (USVE)

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** iTRAFFIC (general)
- **Actualiza a:** [2026-12-04-reservas-filtradas-por-vendedor-del-usuario-usve.md](2026-12-04-reservas-filtradas-por-vendedor-del-usuario-usve.md)

## Objetivo
Saber si un usuario con vendedor asociado ve las reservas sin vendedor asignado.

## Estado final
No las ve. Verificado por lectura de código, sin probar en pantalla.

## Decisiones y por qué
- El listado filtra por igualdad exacta (`EqualityFilter` sobre `Cod_vdor`): vendedor vacío o 0 queda afuera. [código]
- Las ven los usuarios sin parámetro USVE. [código]

## Archivos, tablas y objetos relevantes
Softur.Serenity: `E_Ventas/Reserva/ReservaGrid.ts`, `ReservaRow`; tabla `reserva` (`cod_vdor`).

## Cambios hechos
Ninguno en el sistema.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
Una reserva sin vendedor puede quedar sin que ningún vendedor la vea. [hipótesis]

## Pendientes
No aplica.

## Cómo validar
Con un usuario con USVE, buscar en Ventas › Reservas una reserva sin vendedor: no debe aparecer.

## Datos que pueden quedar viejos
Comportamiento del filtro (foto al 2026-12-04).
