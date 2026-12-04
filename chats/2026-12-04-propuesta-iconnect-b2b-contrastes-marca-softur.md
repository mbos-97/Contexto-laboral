# Propuesta comercial iCONNECT B2B para Contrastes con marca Softur

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** Contrastes
- **Actualiza a:** No aplica (parte del PDF "P- CONTRASTES CLAVIS B2B", V 1.0 del 20/05/24). Plantilla: [propuesta de Cuenca del Plata](2026-11-25-propuesta-itinerario-dinamico-whatsapp-cuenca-del-plata.md)

## Objetivo
Pasar el presupuesto "Clavis B2B" de Contrastes a la marca nueva de Softur. La herramienta ahora se llama **iCONNECT B2B**, con capturas tomadas de la demo.

## Estado final
Terminado: Word y PDF de 8 páginas, revisados página por página. Falta que la usuaria confirme precios y lo envíe.

## Decisiones y por qué
- Lo que se presupuestaba como "Clavis B2B" ahora se ofrece como iCONNECT B2B. [decisión]
- Precios, plazos y condiciones iguales a los del original; sólo se calcularon los importes del 50%. [datos]
- Sin tabla de versión/vencimiento y con fecha del día, como en las últimas propuestas. La vigencia no figura. [hipótesis]
- En el pie de este documento CLAVIS pasó a iCONNECT (la plantilla sigue diciendo CLAVIS). [hipótesis]
- Las capturas van sin el encabezado de la demo, que muestra el logo anterior de Softur. [datos]
- Portada con banda completa: no hay logo de Contrastes. [datos]

## Archivos, tablas y objetos relevantes
- `Entregables\Propuesta comercial - iCONNECT B2B - Contrastes (marca Softur).docx` y `.pdf`.
- Demo: sitio de test `iTraffic_Caracol.IconnectPlus`, usuario demo. Módulos: Hoteles, Paquetes, Circuitos, Traslados, Excursiones, Grupales, Fixture, Mi panel.
- Softur.Serenity: se hizo `git pull` y sólo se ubicaron archivos que mencionan iConnect (`ScriptsBD/Sp/iServiciosMuelleWeb.sql`, `Func/json_TarifaMuelleweb.sql`, `Sp/Reserva_PostConvertToBookingCMS.sql`, migración `DefaultDB_20231209_114100_IconnectInicial.cs`). No se leyó su contenido.

## Cambios hechos
- Secciones: iCONNECT B2B, Módulos de venta, Pasos de venta (6, con captura debajo), Calendario, Costos y forma de pago, Condiciones generales.
- En la demo quedó un presupuesto de prueba en el carrito: Nro 015720 / backoffice 1249 (excursión Segovia, 11/03/2027). No se confirmó ninguna reserva.

## Errores y cómo se resolvieron
- Hoteles sin disponibilidad en la demo — se usó la pantalla de búsqueda y "Hoteles destacados".
- Fixture da error de servidor — no se usó.
- Añadir el paquete (BUE-MAD, 11/03/2027, 5 noches) dejó el sitio con 504 por unos minutos y no se agregó — se usó sólo la ficha. No repetirlo.
- Las excursiones muestran "USD 0,00" e importe bruto 0 en el carrito (todo figura como gastos) — se recortó la captura para mostrar el total.

## Riesgos
- Los precios son de mayo de 2024.
- El paso de forma de pago viene del presupuesto original; no se verificó en la demo, porque exige enviar los datos de pasajeros.

## Pendientes
- [ ] Confirmar precios y vigencia, y enviar la propuesta — usuaria.
- [ ] Definir si el pie de la plantilla cambia CLAVIS por iCONNECT en todos los documentos — usuaria.

## Cómo validar
- Comparar las secciones 04 y 05 con las páginas 8 y 9 del PDF original.
- Buscar "Clavis" en el Word: no debe aparecer.

## Datos que pueden quedar viejos
- Setup USD 5.500 + soporte USD 275/mes, sin IVA; 50% de anticipo y saldo a 30, 60 y 90 días (precios de mayo 2024, foto al 2026-12-04).
- Plazos: + 10 días, 15 a 30 días, + 60/90 días (foto al 2026-12-04).
