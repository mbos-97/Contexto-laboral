# Agencias contactadas para FITUR 2027, parte 2: corte de prospectos

- **Fecha:** 2026-12-23
- **Proyecto / cliente:** Softur — participación en FITUR 2027
- **Actualiza a:** [parte 1](2026-12-23-agencias-contactadas-fitur-2027-live-connect.md)

## Objetivo
Sumar al Excel, en la misma hoja, un corte con los prospectos con los que ya se tuvo contacto.

## Estado final
Terminado.

## Decisiones y por qué
- Título del corte: "Agencias con las que ya se tuvo contacto - prospectos", con 5 agencias dictadas por la usuaria. [decisión]

## Archivos, tablas y objetos relevantes
- `Entregables/FITUR 2027 - Agencias contactadas 21 al 23 de enero.xlsx`, hoja Agencias, filas 32 a 38.
- Softur.Serenity: no se consultó (no aplica).

## Cambios hechos
Corte nuevo debajo de la tabla. Se conservó la fila que la usuaria había agregado a mano (Manureva).

## Errores y cómo se resolvieron
- El archivo estaba abierto en Excel y no se podía abrir por COM — se editó la instancia abierta con `GetActiveObject` desde `powershell.exe` 5.1, tras verificar que no hubiera cambios sin guardar.

## Riesgos
No aplica.

## Pendientes
- [ ] Confirmar fecha y hora de Manureva: en el Excel figura 21/01 12:00 y en Live Connect, 20/01 12:30 — usuaria.

## Cómo validar
Abrir el Excel y revisar el corte debajo de la tabla principal.

## Datos que pueden quedar viejos
- 26 agencias en la tabla: 3 aceptadas, 9 rechazadas, 14 pendientes — (foto al 2026-12-23)
