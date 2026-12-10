# Tabla de medios de pago ARAMI SRL para mail

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** ARAMI SRL
- **Actualiza a:** No aplica

## Objetivo
Cruzar los establecimientos (portal adquirente, pestaña Online) con las cuentas contables de tarjetas de crédito y armar una tabla para pegar en el cuerpo de un mail.

## Estado final
Terminado. Tabla HTML en `Entregables/Tabla-medios-de-pago-ARAMI.html`.

## Decisiones y por qué
- Una fila por medio de pago, cruzando por marca — pedido del usuario. [usuario]
- Columna "ID medio de pago" vacía para completar — el dato no venía en las capturas. [usuario]
- Formato HTML con estilos inline — pega bien en Outlook. [criterio]

## Archivos, tablas y objetos relevantes
- Capturas del usuario: establecimientos por marca (todos Banco Santander Río, rubro 7011) y plan de cuentas 1-1-40-xxxx.
- No se consultó Softur.Serenity.

## Cambios hechos
- Creado `Entregables/Tabla-medios-de-pago-ARAMI.html`.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Discover no tiene cuenta contable visible; Electron no tiene establecimiento. Algunas filas del plan de cuentas venían tachadas y no se usaron.

## Pendientes
- [ ] Completar ID medio de pago — usuario.

## Cómo validar
Abrir el HTML, copiar la tabla y pegarla en un mail nuevo.

## Datos que pueden quedar viejos
- Nros. de establecimiento y cuentas — según capturas (foto al 2026-11-30)
