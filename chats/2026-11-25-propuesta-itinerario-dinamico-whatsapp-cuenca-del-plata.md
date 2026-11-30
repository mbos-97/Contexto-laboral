# Propuesta comercial Itinerario dinámico + WhatsApp para Cuenca del Plata (marca Softur)

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Cuenca del Plata — iTRAFFIC
- **Actualiza a:** No aplica (adapta la propuesta "P - IT DINAMICO + WHATSAPP" de abril 2024, hecha para Destinos Australes)

## Objetivo
Pasar a la marca Softur nueva y a Cuenca del Plata la propuesta comercial de Itinerario total dinámico con integración de WhatsApp.

## Estado final
Terminado, 7 páginas: `Trabajo/Entregables/Propuesta comercial - Itinerario dinamico + WhatsApp - Cuenca del Plata (marca Softur).docx` y `.pdf`. El original (`P - IT DINAMICO + WHATSAPP (1).docx`) no se tocó.

## Decisiones y por qué
- Precios, plazos y condiciones iguales al original: setup USD 2.500 + soporte USD 50/mes sin IVA; mensajería prepaga desde USD 0,10 + IVA por envío; línea WhatsApp USA USD 1/mes o ARG USD 9/mes; pago 50/30/20 (USD 1.250 / 750 / 500, calculados); soporte mínimo 6 meses, baja desde el 7.º mes; calendario 1-45 / 45-70 / 70-80 días; tipo de cambio BNA billete. [decisión]
- Estructura: portada (banda Tinta con logo Softur + logo Cuenca del Plata, datos y tabla "Qué incluye"); 01 Itinerario total dinámico (cómo funciona en 4 pasos, formato preestablecido, Banner Page, encuesta); 02 Integración con WhatsApp (4 validaciones, recuadros de crédito e "Importante"); 03 Calendario; 04 Costos y forma de pago; 05 Condiciones generales. Sin "Próximos pasos". [decisión]
- Se quitaron la tabla de versiones (autor, vencimiento 25/04/24) y la imagen decorativa de la portada vieja; no se puso vigencia (igual que en las propuestas Marpatag). [hipótesis]
- Se omitió una captura casi repetida del itinerario (Detalles del viaje, días 2 y 3); quedan 8 capturas del original. [decisión]
- La tabla de costos del original era una imagen (con "DESTINOS AUSTRALES"); se rehízo como tabla de marca. [datos]

## Archivos, tablas y objetos relevantes
- Paquete base: `Entregables/Propuesta comercial - Importador Despegar e Interfaz Get Your Guide - Marpatag (marca Softur).docx` (estilos, fuentes, encabezado, pie). Portada con logos tomada de `Proceso de cancelaciones - Cuenca del Plata (marca Softur).docx`.
- Softur.Serenity: no se consultó (sólo cambio de marca; el texto de producto es del original).

## Cambios hechos
- Se crearon el .docx y el .pdf en Entregables (generados con PowerShell desde el scratchpad, no persistente).

## Errores y cómo se resolvieron
- `$pid` es variable automática de PowerShell (`$PID`) — usar otro nombre para contadores.
- `(**)` se perdía con el parser de negritas `**...**` — usar un marcador `{AST}` que se reemplaza por `*` al escribir el texto.
- Recuadros sueltos quedaban solos en una página — se unieron recuadros y se achicaron capturas (de 9 a 7 páginas).

## Riesgos
- Los precios son de abril 2024; conviene confirmarlos antes de enviar. [hipótesis]
- Las capturas muestran el itinerario demo de Softur (Iguazú, "Por qué nosotros" con texto lorem ipsum y un teléfono demo en "Verificá tus datos"). [datos]

## Pendientes
- [ ] Confirmar vigencia de precios (USD 2.500 / USD 50 / USD 0,10) y enviar la propuesta a Cuenca del Plata — usuaria.

## Cómo validar
Abrir el PDF: 7 páginas; p. 1 portada con ambos logos; p. 2 sección 01; p. 3-4 capturas del formato y encuesta; p. 5 WhatsApp; p. 6 calendario y costos; p. 7 nota de mensajería y condiciones.

## Datos que pueden quedar viejos
- Precios del original — abril 2024 — (foto al 2026-11-25)
- Costos de línea WhatsApp y mensaje — USD 1 / USD 9 / USD 0,10 — (foto al 2026-11-25)
