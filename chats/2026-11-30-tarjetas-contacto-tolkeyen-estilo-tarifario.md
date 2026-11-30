# Tarjetas de contacto de Tolkeyen con el estilo del tarifario web

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Tolkeyen Patagonia — tarifario web (iTraffic_Tolkeyen.PriceList)
- **Actualiza a:** No aplica

## Objetivo
Rehacer una captura de baja calidad con 9 tarjetas de contacto (comercial, producto, reservas, administración, guardias operativas), usando los colores y la tipografía del tarifario web.

## Estado final
Terminado. PNG en alta resolución (2320×1332).

## Decisiones y por qué
- Estilo tomado del sitio abierto en el navegador: Roboto; azul de nav/footer #34568A; títulos #015287; acento naranja #EC6E46 (tarjetas de destino); bordes redondeados de 8 px. [datos]
- Cada tarjeta muestra el área en naranja, el nombre en azul y el puesto en cursiva; los íconos van en círculos azules. [decisión]
- El nombre en la tarjeta de Administración quedó como "Facturación" porque el original no tenía uno; se tomó del correo. [hipótesis]
- El correo de una de las tarjetas de reservas estaba tapado en el original; se completó siguiendo la secuencia de numeración. Hay que confirmarlo. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/Contactos_Tolkeyen.png`
- La fuente HTML quedó en el scratchpad de la sesión (temporal).

## Cambios hechos
- Tarjetas armadas en HTML y exportadas con Edge headless (`--screenshot`, escala 2x).

## Errores y cómo se resolvieron
- Edge no abría el archivo con la ruta en formato bash — se pasó la URL file:/// con la ruta de Windows.

## Riesgos
- La imagen tiene datos de contacto del personal del cliente: no publicarla fuera del uso del cliente.

## Pendientes
- [ ] Confirmar el correo de la tarjeta de reservas que estaba tapado — usuario.

## Cómo validar
Comparar cada dato con la captura original.

## Datos que pueden quedar viejos
- Paleta del tarifario — #34568A / #015287 / #EC6E46 — (foto al 2026-11-30)
