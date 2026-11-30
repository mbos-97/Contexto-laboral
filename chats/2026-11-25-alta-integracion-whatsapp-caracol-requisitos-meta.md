# Alta de integración con WhatsApp (Caracol) actualizada con los requisitos vigentes de Meta

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Caracol (código 00325) — iTRAFFIC, integración con WhatsApp
- **Actualiza a:** No aplica (rehace `Downloads/_ALTA INTEGRACIÓN WHATSAPP.docx`; relacionado con [2026-11-25-propuesta-itinerario-dinamico-whatsapp-cuenca-del-plata.md](2026-11-25-propuesta-itinerario-dinamico-whatsapp-cuenca-del-plata.md))

## Objetivo
Mejorar el comprobante de alta de la integración con WhatsApp, verificar en Meta que el proceso siga igual y detallar qué se necesita para verificar las cuentas.

## Estado final
Terminado, 7 páginas: `Trabajo/Entregables/Alta integracion WhatsApp - Caracol (marca Softur).docx` y `.pdf`. El original no se tocó.

## Decisiones y por qué
- Estructura de formulario con marca Softur: portada con resumen (6 pasos y responsable); 01 Acceso al portfolio comercial; 02 Verificación del negocio; 03 Línea y nombre visible; 04 Plantilla (ES/EN); 05 Crédito; 06 Criterio de envío. Campos para completar en cada sección. [decisión]
- Se quitaron las capturas de Facebook del original (interfaz 2021-2022 con datos de Softur y nombres de personas); los pasos se describen en texto con la terminología actual. Queda sólo la captura del mensaje de ejemplo. [decisión]
- Se mantuvieron los correos a invitar del original (gustavo@softur.com.ar y una cuenta gmail), líneas USA USD 1 / ARG USD 9, mensaje desde USD 0,10 + IVA y pago por Payoneer en dólar tarjeta. [decisión]
- Se agregó la opción "Número propio" de la empresa con sus requisitos, y el criterio "Por día y tipo de reserva" (existe en el código). [código]

## Requisitos vigentes de Meta / WhatsApp (verificados en páginas oficiales el 2026-11-25)
- "Business Manager" ahora es **portfolio comercial** en Meta Business Suite; el permiso "Administrador" es **Control total**. Se agrega gente en Configuración › Personas › Invitar a personas; el correo tiene que ser el de su cuenta de Facebook. [datos]
- Verificación: sólo quien tiene control total; Configuración › **Centro de seguridad › Iniciar verificación**; nombre legal, dirección, teléfono y sitio web tienen que coincidir exactamente con la entidad legal; sitio con https; confirmación por correo, teléfono, SMS, WhatsApp o dominio (metaetiqueta/DNS); respuesta hasta 14 días hábiles; si se editan los datos hay que verificar de nuevo. [datos]
- Documentos aceptados: estatuto/acta constitutiva, registro o licencia, documento fiscal oficial (no los presentados por el propio negocio), extracto bancario; factura de servicios sólo para dirección/teléfono. Vigentes, emitidos por autoridad, en español aceptado. Validan nombre legal + dirección o teléfono. [datos]
- Límites: sin verificar 250 destinatarios únicos por 24 h (por portfolio, todas las líneas) y 2 números; verificado 2.000 y escalado automático a 10.000 / 100.000 / sin límite. Twilio exige verificación para producción. [datos]
- Número: no puede estar en uso en la app de WhatsApp (hay que borrar la cuenta), tiene que recibir SMS o llamada, PIN de dos pasos obligatorio. Nombre visible: relación con nombre legal/marca visible en el sitio, no genérico ni sólo ubicación, sin "oficial"/"verificado"/Meta/WhatsApp, sin promoción ni formato web/correo. [datos]
- Plantillas: cada idioma es una plantilla aparte; variables `{{1}}` con ejemplo obligatorio; cuerpo máx. 1.024 caracteres. Categoría utility = no promocional y ligada a la compra del usuario; si mezcla promoción se aprueba como marketing (más del doble de costo). El mensaje de ejemplo actual ("visitar nuestra página para conocer otras excursiones") tiene contenido promocional. [datos]
- Precio Meta por mensaje entregado desde el 01/07/2025 (marketing, utility, authentication; service con 1.000 gratis por número/mes desde el 01/10/2026). [datos]

## Archivos, tablas y objetos relevantes
- Softur.Serenity (git pull OK): proveedor **Twilio** (`Message_MsgType`: "WHATSAPP BY TWILIO", migración `DefaultDB_20211214_184000_Add_Tables_Message.cs`). [código]
- `ScriptsBD/Sp/iNotificaciones_createfromvalident.sql`: habilita con config `LNOTIFICAWSP`; por destino si `WSPXDESTINO`, si no por comodín del servicio; `TODO` = todos los destinos; `TIPONOTIFICACIONTR` = por letra de tipo de reserva (tipo `TR..`). Reservas sin celular que empiece con "+" (largo > 5) se informan como "RESERVAS NO OK" (o cortan el envío salvo `VALIDCELUWSPWARNING`). [código]
- `ScriptsBD/Sp/MessageWspProccessFromNotificacion.sql` y `MessageWspCreateReserva.sql`: excluye estados `CL`, `CX`, `NO`, descripciones que empiezan con "--" y "DIA LIBRE"; un mensaje por reserva y plantilla (no duplica `MessageWsp` por `idreserva`+`parentid`); va al primer pasajero con celular válido; idioma por `reserva.oricont` si `WSPXIDIOMA`; plantilla en `parame` código `TWS1` (retorno = idioma, descrip = id de plantilla); link según `FORMATOITWSP`; sin `WSPMODOPROD` envía al celular de prueba `MOVILTESTWSP`; remitente `MOVILFROMWSP`. [código]
- Fuentes oficiales: facebook.com/business/help 2058515294227817 (verificación), 159334372093366 (documentos), 757569725593362 (nombre visible), 2169003770027706 (agregar personas); developers.facebook.com/docs/whatsapp messaging-limits, pricing, templates; twilio.com/docs/whatsapp/self-sign-up.

## Cambios hechos
- Se crearon el .docx y el .pdf en Entregables (generador PowerShell en el scratchpad, no persistente).

## Errores y cómo se resolvieron
- Páginas de ayuda de Meta no cargaban por fetch — se leyeron con el navegador integrado.
- En PowerShell `@(@('a','b'))` aplana un arreglo de una sola fila — usar `@(,@('a','b'))`.
- Un salto de página en párrafo propio generaba una hoja en blanco cuando la anterior quedaba justa — usar `pageBreakBefore` en el título de la sección.

## Riesgos
- Incluir una cuenta gmail con **control total** del portfolio del cliente es un riesgo de seguridad; Meta recomienda dar sólo el acceso necesario. [hipótesis]
- El documento fiscal (constancia de ARCA) se puso como ejemplo; Meta no lista documentos por país. [hipótesis]
- El costo USD 0,10 por mensaje puede quedar corto si la plantilla se aprueba como marketing. [hipótesis]

## Pendientes
- [ ] Confirmar si se sigue invitando a la cuenta gmail o se reemplaza por una cuenta de Softur — usuaria.
- [ ] Revisar el texto de la plantilla de Caracol para que no tenga contenido promocional — usuaria.

## Cómo validar
PDF de 7 páginas: portada con resumen; 01 con business_id e invitación; 02 con pasos del Centro de seguridad y tabla de documentos; 03 líneas y nombre visible; 04 ejemplo y dos cuadros de texto; 05 crédito; 06 criterios.

## Datos que pueden quedar viejos
- Límites de mensajería 250 / 2.000 — (foto al 2026-11-25)
- Respuesta de verificación hasta 14 días hábiles — (foto al 2026-11-25)
- Líneas USD 1 / USD 9; mensaje desde USD 0,10 + IVA — (foto al 2026-11-25)
