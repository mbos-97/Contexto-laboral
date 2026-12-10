# Tolkeyen: maqueta del login con panel izquierdo transparente

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Tolkeyen Patagonia Turismo (pantalla de login)
- **Actualiza a:** No aplica (relacionado: [maqueta home PriceList](2026-11-20-tolkeyen-pricelist-home-logos.md))

## Objetivo
Generar una imagen de referencia del cambio pedido por el cliente: campos de ingreso en el margen izquierdo, alargados hasta el final de la hoja, con fondo transparente para que se vea la imagen de portada.

## Estado final
Terminado. Maqueta PNG 1920×1080 en Entregables.

## Decisiones y por qué
- Panel izquierdo de alto completo (540 px de ancho), blanco al 55 % con desenfoque suave detrás — deja ver la portada y mantiene legibles los campos. [decisión]
- Se conservan logo, etiquetas, botón INGRESAR y "¿Olvidaste tu contraseña?" del login actual; sólo cambia la ubicación y el fondo. [decisión]
- La portada se armó recortando la foto original sin la tarjeta (para que no quede el recuadro viejo); es sólo referencia visual. [hipótesis: en producción se usa la foto completa del carrusel]

## Archivos, tablas y objetos relevantes
- `Entregables/Tolkeyen_Login_Propuesta_Panel_Izquierdo.png`
- Softur.Serenity: no se consultó (cambio sólo visual sobre captura del cliente).

## Cambios hechos
- Creada la maqueta (HTML renderizado con Chrome headless; el HTML quedó en la carpeta temporal, no se conserva).

## Errores y cómo se resolvieron
- El logo traía fondo blanco que tapaba la transparencia — se quitó el blanco por píxel en canvas.

## Riesgos
- Sobre fotos muy claras del carrusel el contraste del texto puede bajar; quizás convenga subir la opacidad al implementar.

## Pendientes
- [ ] Enviar la maqueta al cliente para aprobación — comercial.

## Cómo validar
Abrir el PNG: panel a la izquierda de arriba a abajo, portada visible a través del panel.

## Datos que pueden quedar viejos
No aplica.
