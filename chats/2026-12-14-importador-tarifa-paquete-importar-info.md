# Importador de tarifa de paquete en Importar Inf.

- **Fecha:** 2026-12-14
- **Proyecto / cliente:** Softur / iTRAFFIC (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Saber si existe en Serenity un importador de tarifas de paquete desde Importar Info.

## Estado final
Terminado: existe el tipo de importación **"Paquete Tercero con Tarifa"**.

## Decisiones y por qué
- Menú: Varios › "Importar Inf." (`N_Varios/ImportFile`). Los tipos de importación son registros `ImportTipo` + `ImportPlantilla` + `ImportColumns`, cada uno con un SP. [código]
- "Paquete Tercero con Tarifa" (SP `IImport_PaqueteTercero`, plantilla `PaqueteTercerotxtformat`, archivo separado por `;`): crea el paquete completo (`paquete`, `det_paq`, vuelos `Paqvuelo`/`Tramo`, hoteles, servicios, textos `Textgen`, y si faltan también ciudades, aeropuertos, proveedores y servicios), cupos por fecha y la tarifa: `Tarifpaq` (período Fec_desde/Fec_hasta, moneda, categoría REGRT, prioridad PQ), `Tarifpah` por habitación SGL/DBL/TPL y `Tarifpac` (tarifa, impuestos, imp. país). [código]
- Columnas: CODIGO, TITULO, DESTINO_PAQ, vuelo (origen, destino, cía, nro, día, horas), hotel (destino, nombre, cat, día desde/hasta), servicio (destino, descripción, ícono, cat, día desde/hasta), FECHA_CUPO, CANT_LUGARES, MONEDA, FEC_DESDE, FEC_HASTA, TARIFA/IMPUESTO/IMP_PAIS por SGL/DWL/TPL, OBSERVACIONES, ITINERARIO, DETALLE, VARIANTE, IDPAQUETE_ORIGEN (más columnas VACIO de separación). [código]
- Limitaciones: tiene fijos operador 51 y proveedor 3195 para la cabecera del paquete (se armó para un cliente puntual); si el período de tarifa ya existe no lo vuelve a insertar (no actualiza precios); no es un importador "sólo tarifa" de un paquete existente. [código] El alta de la plantilla está en `Migrations/DefaultDB/Scripts/` (no `Sp_Configs`): puede no estar dada de alta en todas las bases. [hipótesis]
- No hay otro importador de tarifas de paquete; los de tarifa son de servicio (`PlantillaImport_Tarifa ServicioV3/MDZ`, `Cost_Ser`) y hotel (`CostoHtl`). `Import_CircuitosPolonia` importa reservas de circuitos, no tarifas. [código]

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Model/Migrations/DefaultDB/Scripts/DefaultDB_20201104_194400_Planilla_Import_PaqueteTercero.sql` (UTF-16)
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/IImport_PaqueteTercero.sql`
- `Softur.Serene.Web/Common/Navigation/NavigationItems.cs` (link 1310 "N_varios/Importar Inf.")
- Tablas: `ImportTipo`, `ImportPlantilla`, `ImportColumns`, `paquete`, `det_paq`, `Tarifpaq`, `Tarifpah`, `Tarifpac`.

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Usarlo en otro cliente sin ajustar operador/proveedor fijos deja los paquetes con datos de otra base.

## Pendientes
No aplica.

## Cómo validar
En la base del cliente: `select * from ImportTipo where sp='IImport_PaqueteTercero'`; en Importar Inf. debe aparecer el tipo "Paquete Tercero con Tarifa".

## Datos que pueden quedar viejos
No aplica.
