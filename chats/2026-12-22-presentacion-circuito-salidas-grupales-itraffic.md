# Presentación: circuito de salidas grupales en iTRAFFIC

- **Fecha:** 2026-12-22
- **Proyecto / cliente:** Softur, material comercial (base para demos)
- **Actualiza a:** [2026-11-06-correo-migracion-traffic-a-itraffic-grupos-y-ficha.md](2026-11-06-correo-migracion-traffic-a-itraffic-grupos-y-ficha.md)

## Objetivo
Armar un PDF con el estilo de la presentación institucional ("09-25 PPT SOFTUR.pdf") que recorra el circuito de una salida grupal, con el folleto "06-13 FOLLETO GRUPALES" y el código como fuentes.

## Estado final
Terminado: PDF de 15 páginas 16:9 en Entregables. Falta la revisión de la usuaria.

## Decisiones y por qué
- Orden del circuito: paquete, salida y reglas, autoinscripción por link, doble impacto (autogestión del pasajero y reserva automática), gestión interna, reportes administrativos. `[decisión]`
- No se usa la palabra "contrato": se habla de "salida". `[decisión]`
- Las pantallas son ilustrativas, con datos ficticios coherentes entre páginas, y están rotuladas así. `[decisión]`

## Archivos, tablas y objetos relevantes
- Entregable: `Entregables/Presentacion - Circuito Salidas Grupales iTRAFFIC (marca Softur).pdf`.
- `Modules/M_Estudiantil` (menú Grupos, Planes, Recargos, TipoPaxGrupos; clase `STUD`): `ContratoForm` con solapas Contrato, Colegio, Incremento, Plan, Vendedor y Descuentos; seña, fecha límite, pasajeros previstos y liberados. `[código]`
- Incremento por fecha: `Contrato_Incremento` (fecha, porcentaje, importe); `fsp_TraeMontoContratoPax` toma el último importe con fecha <= hoy. `[código]`
- Inscripción a reserva: la inscripción queda en `Contrato_PreAsigna` (pasajero, plan, vendedor, tipo); `ReservaTask_CreateFromContrato_Preasigna` procesa hasta 10 pendientes por corrida y llama a `Itraffic_ConvertContratoInRva`, que crea reserva, servicios, pasajero, factura y cuponera. `[código]`
- Autogestión: `MailCreateAutogestionContrato` envía link, usuario y clave, sólo con config `MAILGESTIONCONTRATO` = `.T.`; texto en `parame` `TEMR`/`MAUT`. El sitio es una app aparte (`SelfAccount`). `[código]`
- Seña: `MailCreateBotonMercadoPagoReservaContrato` (config `MAILSENIACONTRATO`). `[código]`
- Reportes: `CONTRATOSALDO1`, `CONTRATOCONTROLSALDOS`, `RESERVACONTRATOAGRUPADO`, `Pasajerosconmora`, `HOTELCUPOS1_Rooming`; mora en `iLRESERVA_MORA_CARTERA_ListItraffic`; utilidad por reserva en `iLRESERVA_List_Grupos_Itraffic`. `[código]`

## Cambios hechos
- PDF nuevo. No se tocó Softur.Serenity (sólo `git pull` y lectura).

## Errores y cómo se resolvieron
- Las fotos del folleto están en CMYK y salen en negativo: se convirtieron con WIC, R = C*K/255 sobre los valores invertidos.
- El PDF se arma en HTML y se imprime con Edge headless (`--print-to-pdf`, `@page` 1280x720); tipografías Quicksand y Raleway desde Google Fonts.

## Riesgos
- El formulario web de autoinscripción no está en Serenity: sólo se ve lo que hace iTRAFFIC con la inscripción. `[hipótesis]`
- No se encontró un reporte único de rentabilidad por salida ni un envío genérico de reclamos por mora: el aviso de mora del código tiene textos de un cliente. `[código]`

## Pendientes
- [ ] Confirmar qué entorno muestra la autoinscripción y la autogestión para la demo (usuaria).
- [ ] Reemplazar las pantallas ilustrativas por capturas reales, si se quiere (usuaria).

## Cómo validar
Abrir el PDF y recorrer las 15 páginas contra el circuito pedido.

## Datos que pueden quedar viejos
- Dirección, teléfono y QR de la última página: copiados del folleto (foto al 2026-12-22).
