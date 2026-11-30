# Tolkeyen PriceList: maqueta del home con logos intercambiados

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Tolkeyen — iTRAFFIC PriceList (itraffic.dyndns.org/iTraffic_Tolkeyen.PriceList)
- **Actualiza a:** No aplica

## Objetivo
Ver cómo queda el home con el logo de la agencia (Quarum Experience) a la derecha, junto al usuario, y el logo de Tolkeyen en el lugar del logo de la agencia (arriba a la izquierda).

## Estado final
Terminado como **maqueta visual**: el cambio se aplicó sólo en el navegador (DOM), no en el sitio. Al recargar la página vuelve a como estaba.

## Decisiones y por qué
- Hacer la maqueta en el navegador — el código de PriceList no está en Softur.Serenity ni en otro repo local. [código]
- El logo de la agencia reemplaza el ícono de persona del usuario (user.png), sobre fondo blanco con bordes redondeados para que se lea sobre el azul. [decisión]

## Archivos, tablas y objetos relevantes
- Logo izquierdo: `.logo-container a.logo img` → hoy toma `iTraffic_Tolkeyen/upload/IMAGEN1s/00000/00000226_...png` (logo agencia). [datos]
- Ícono de usuario: `#userDropdown img` → `Agents/00197/images/user.png`. [datos]
- Logo Tolkeyen (SVG, Dropbox): guardado en `Entregables/tolkeyen-logo.svg`.
- Captura de la maqueta: `Entregables/Tolkeyen-PriceList-home-maqueta-logos.jpg`.
- Softur.Serenity: se buscó un proyecto PriceList (*.csproj) sin resultados.

## Cambios hechos
Ninguno en el sitio ni en código. Sólo maqueta en el navegador y archivos en Entregables.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
Para dejarlo fijo hay que tocar el layout/header de PriceList (Umbraco, agente 00197) o la imagen configurada como logo; lo tiene que hacer desarrollo.

## Pendientes
- [ ] Pasar el cambio a desarrollo si se aprueba la maqueta — comercial.

## Cómo validar
Abrir la captura en Entregables y comparar con el home actual.

## Datos que pueden quedar viejos
- Agente PriceList Tolkeyen — 00197 — (foto al 2026-11-20)
