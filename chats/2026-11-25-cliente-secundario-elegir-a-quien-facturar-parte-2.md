# Cliente secundario en Cuenca: configuración actual

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Cuenca / iTRAFFIC
- **Actualiza a:** [2026-11-25-cliente-secundario-elegir-a-quien-facturar.md](2026-11-25-cliente-secundario-elegir-a-quien-facturar.md)

## Objetivo
Relevar en Cuenca las configs que deciden a quién sale la factura con cliente secundario.

## Estado final
Terminado. Se leyó la tabla de configuraciones de Cuenca (sólo lectura). No se cambió nada.

## Decisiones y por qué
- Cuenca ya tiene `lfacagciados = .T.`: con secundario cargado, la factura sale con los datos del secundario. No hace falta activar nada. [datos]
- `LTRAEDOCUPAX = .T.`: si el principal es `CF`, `UCD` o `V`, los datos del primer pasajero pisan CUIT, nombre y dirección del secundario (la letra queda la del secundario). Para facturar al secundario, el principal no debe ser consumidor final. [datos] [código]
- `LFACCLIRVASECUCUNDARIO` e `IT_RVA_DATOSFACTURACION` no existen en Cuenca: la sección "Datos de Facturación" de la reserva no se ve. [datos]
- `INFO1CODAGCIA2 = .F.` y `LCCMUESTRACLISECUNDARIO` no existe: el secundario no se ve en la ficha operativa ni en saldos. [datos]

## Archivos, tablas y objetos relevantes
- Cuenca: tabla `config` vía servicio `Services/L_Configuraciones/Config/List`.
- Código: ver la memoria anterior.

## Cambios hechos
Sólo consulta.

## Errores y cómo se resolvieron
- Claude in Chrome no conectaba — Cuenca estaba abierto en el navegador de la app — se usó ese.

## Riesgos
- Con `LTRAEDOCUPAX` y principal consumidor final, la factura puede salir a nombre del pasajero aunque haya secundario. [código]

## Pendientes
No aplica.

## Cómo validar
En Cuenca: reserva con principal RI y secundario; facturar y ver CUIT y razón social del secundario. Repetir sin secundario.

## Datos que pueden quedar viejos
- `lfacagciados` — `.T.`; `LTRAEDOCUPAX` — `.T.`; `INFO1CODAGCIA2` — `.F.`; `LFACCLIRVASECUCUNDARIO`, `IT_RVA_DATOSFACTURACION`, `LCCMUESTRACLISECUNDARIO` — no existen — (foto al 2026-11-25)
