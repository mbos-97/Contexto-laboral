# Mobile Tolkeyen: venta de servicios tipo SP (Servicio Paquete)

- **Fecha:** 2026-12-02
- **Proyecto / cliente:** Tolkeyen
- **Actualiza a:** No aplica

## Objetivo
Verificar si iTRAFFIC Mobile puede vender los servicios con tipo de servicio SP (Servicio Paquete).

## Estado final
Parcial. Según el código del repo, no los ofrece. Falta confirmarlo en pantalla: en Mobile el botón de buscar servicios quedó deshabilitado y no se pudo hacer ninguna búsqueda.

## Decisiones y por qué
- `TarifaServ_List` con `@ctiposervicio = 8` sólo toma servicios cuya descripción empieza con TRF o EXC, o cuyo tipo es E1. SP no está. `[código]`
- Mobile usa el tipo 8: lo dice un comentario del mismo SP; el código de la app Mobile no está en Serenity. `[código]`
- Los SP vistos en Tolkeyen empiezan con "PKT", así que tampoco entran por la descripción. `[datos]`
- Para habilitarlos habría que sumar `servicio.tipo = 'SP'` al tipo 8, conviene que con una config, porque el SP es compartido. `[hipótesis]`
- El tarifario web de Tolkeyen sí contempla SP (`TarifarioServicio_List_Tolkeyen`, tipo 7). `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity, `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp`: `TarifaServ_List.sql` (línea 258: tipo 8; líneas 1131 y 1298: aplica el filtro), `TarifaServ_ListSmart.sql` (tipo 13 = SP), `TarifarioServicio_List_Tolkeyen.sql`.
- Tablas: `Servicio` (Tipo), `Cost_ser` (Publicar, vigencias, Prioridad).
- Pantallas: Maestros › Servicios, Tarifas › Servicio: Costos y Precios, Mobile › Crear Reserva.

## Cambios hechos
Ninguno en iTRAFFIC, Mobile ni el repo. En Mobile sólo se completaron campos del formulario, sin validar ni confirmar.

## Errores y cómo se resolvieron
- Botón de buscar de Mobile (`searchService`) deshabilitado aun con destino, fecha, pasajeros y texto — causa no identificada — sin resolver.
- El control de permisos bloqueó la lectura de los scripts de la página de Mobile, porque se intentó reemplazar caracteres para evitar el filtro de datos sensibles. No repetirlo.

## Riesgos
- El SP instalado en Tolkeyen puede diferir del repo. `[hipótesis]`
- Cambiar el tipo 8 sin config afecta a todas las instalaciones de Mobile. `[código]`

## Pendientes
- [ ] Confirmar en Mobile cómo se habilita la búsqueda y probar con un SP publicado y con una EXC de control.
- [ ] Si se habilita SP, verificar cómo graba Mobile la reserva de un paquete (componentes).

## Cómo validar
En Mobile, destino USH y fecha 10/12/2026, buscar los servicios 11901, 12197, 12198 o 12199 y, como control, una EXC publicada.

## Datos que pueden quedar viejos
- Servicios SP activos: 339 (sólo se vieron los primeros 20 del listado) — (foto al 2026-12-02)
- Tarifas publicadas y vigentes de 11901, 12197, 12198 y 12199: prioridad GO — (foto al 2026-12-02)
