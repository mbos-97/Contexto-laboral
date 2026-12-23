# Agencias contactadas para FITUR 2027 (agenda de Live Connect)

- **Fecha:** 2026-12-23
- **Proyecto / cliente:** Softur — participación en FITUR 2027
- **Actualiza a:** No aplica

## Objetivo
Pasar a Excel las agencias contactadas en la agenda de Live Connect para el 21, 22 y 23 de enero de 2027, con color según la respuesta.

## Estado final
Terminado.

## Decisiones y por qué
- Verde = respondieron, rojo = rechazaron. [decisión]
- Verde se aplicó a las "Aceptada"; las "Pendiente" quedan sin color porque no hubo respuesta. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/FITUR 2027 - Agencias contactadas 21 al 23 de enero.xlsx`
- Live Connect (IFEMA): `liveconnect-events.ifema.es`, sección Agenda. `liveconnect-community.ifema.es` no sirve para entrar (abre en blanco). [datos]
- Softur.Serenity: no se consultó (no aplica).

## Cambios hechos
Excel nuevo. En Live Connect sólo se leyó.

## Errores y cómo se resolvieron
- La extensión de Chrome no ve las pestañas abiertas por la usuaria — sólo accede a su grupo — se resolvió moviendo la pestaña al grupo de Claude.
- Con un detalle de reunión abierto, el primer clic en otro día sólo cierra el panel — cerrar el panel antes de cambiar de día.
- `Value2` por COM desde PowerShell 7 falla al alternar texto y números — escribir la tabla en bloque con `object[,]`.

## Riesgos
Los estados cambian a medida que las agencias responden.

## Pendientes
No aplica.

## Cómo validar
Abrir cada día en la agenda: relleno sólido = Aceptada, tachado = Rechazada por el otro participante, campana = Pendiente. [datos]

## Datos que pueden quedar viejos
- 21/01: 14 agencias; 22/01: 11; 23/01: ninguna — (foto al 2026-12-23)
- 2 aceptadas, 9 rechazadas, 14 pendientes — (foto al 2026-12-23)
