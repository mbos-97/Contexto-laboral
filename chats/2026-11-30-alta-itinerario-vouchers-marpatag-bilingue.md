# Alta del itinerario de vouchers para Marpatag, bilingüe y con marca Softur

- **Fecha:** 2026-11-30
- **Proyecto / cliente:** Marpatag (código 05045) — itinerario de vouchers (IT: Vouchers, `typeview=itxvoucher`)
- **Actualiza a:** No aplica (toma como base el alta de Latitud, ver [2026-11-26-instructivo-origen-datos-itinerario-vouchers-latitud.md](2026-11-26-instructivo-origen-datos-itinerario-vouchers-latitud.md))

## Objetivo
Convertir el comprobante de alta del voucher/itinerario (el completado por Latitud, abierto en Google Docs) en un formulario en blanco con marca Softur, en español e inglés, para Marpatag, sumando todo lo que hay que pedir desde el principio.

## Estado final
Terminado. `Trabajo/Entregables/Alta Itinerario de vouchers - Marpatag (marca Softur).docx` y `.pdf` (7 páginas A4).

## Decisiones y por qué
- Formulario en blanco: los datos de Latitud (textos, URLs, códigos de servicio 391/79/811/769/2642, teléfonos) quedaron sólo como ejemplos genéricos o se sacaron. El link "Modelo" de la reserva de prueba 407721 (formato de Latitud) no se incluyó. [decisión]
- Bilingüe en línea: cada rótulo en español (negrita) con el inglés debajo en cursiva gris; textos largos en tabla de 2 columnas Español / English. [decisión]
- Secciones: 01 Idiomas, 02 Imagen general, 03 Encabezado y logos, 04 Bienvenida y contacto, 05 Detalle de servicios (opciones + tabla dato / dónde se carga en iTRAFFIC / Sí-No / rótulo ES / rótulo EN + leyendas condicionales), 06 Opcionales (banners), 07 Contenido destacado, 08 Cierre/reseñas/pie, 09 Qué se carga en iTRAFFIC, 10 Antes de enviar. Sin "Próximos pasos". [decisión]
- Agregados respecto del original, tomados del SP del itinerario: [código]
  - Idioma del itinerario = idioma de la reserva (`reserva.Oricont`; por defecto `INGL`); config `IT_ONLYESP` fuerza español.
  - Nombre del servicio por idioma: Textgen SERVICIO 84 (ESPA) / 80 (INGL) / 86 (ALEM).
  - Opciones por config: `NOINCLUYEPROPINA` (oculta peajes/propinas), `SERVICIOS_RO_EXCLUIDOS_IT` (oculta RO), `LSINHORAHOTELENITINERARIO` (hoteles sin hora), `IT_TIPOCAMA` (tipo de cama), `TRANSPORTISTA_IT` (aerolínea en vuelos, ITVW), `TEL_EMERENCIAITAW` / `MAILEMERGENCIAITINERARIO` (emergencias), `ACLARACIONITINERARIO` (aclaración al pie).
  - Datos extra en la tabla: Deja en (`det_rvao.Info2`), hora de regreso, alojamiento, idioma, guía, prestador.
- Medidas de banners (706×211 y 707×210) y "mín. 600 px" del logo son sugerencias tomadas de Latitud, no requisitos del sistema. [hipótesis]

## Archivos, tablas y objetos relevantes
- Origen: Google Docs "Alta - Voucher itinerario-1.docx" (Latitud, 05071), leído con export `format=txt` desde el navegador integrado (la página es canvas y `get_page_text` no trae el texto).
- Softur.Serenity (con `git pull`, sólo lectura): `Softur.Serene/Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iDet_rvait_SelectBooking.sql` (idioma líneas ~437-447; Textgen 84/80/86 ~747; configs citadas arriba). Tablas: `reserva`, `det_rva`, `det_rvao`, `Textgen`, `config`.
- Paquete de marca: el del "Pedido de textos del itinerario en ingles - Latitud Ushuaia (marca Softur).docx" (sin sus capturas).

## Cambios hechos
- Se crearon el .docx y el .pdf en `Entregables`. No se tocó el original ni Softur.Serenity.

## Errores y cómo se resolvieron
- PowerShell no distingue mayúsculas: una variable global `$EN` (estilo inglés) chocaba con el parámetro `$en` de las funciones — renombrar a `$ENS`.
- Comillas escapadas (`` `" ``) dentro de `$( )` anidado en otra cadena rompen el XML — armar el fragmento en variables aparte.
- No matar WINWORD con Stop-Process (lo bloquea el modo auto y puede cerrar documentos de la usuaria).

## Riesgos
- El código 05045 para Marpatag sale de memorias previas (`MailCreateReserva_05045`); confirmar. [hipótesis]
- Las configs del SP son globales a la base; algunas opciones pueden requerir desarrollo si Marpatag usa otro formato del itinerario. [hipótesis]

## Pendientes
No aplica.

## Cómo validar
Abrir el PDF: 7 páginas, secciones 01 a 10, cada rótulo con su traducción en cursiva.

## Datos que pueden quedar viejos
- Lista de configs del itinerario — según `iDet_rvait_SelectBooking.sql` — (foto al 2026-11-30)
