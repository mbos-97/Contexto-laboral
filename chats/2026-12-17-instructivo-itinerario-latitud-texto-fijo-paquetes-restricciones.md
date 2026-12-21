# Instructivo itinerario Latitud: texto fijo vs. datos, servicios ocultos, paquetes y restricciones

- **Fecha:** 2026-12-17
- **Proyecto / cliente:** Latitud Ushuaia (código 05071)
- **Actualiza a:** [2026-12-02-instructivo-itinerario-latitud-capturas-bajo-cada-dato.md](2026-12-02-instructivo-itinerario-latitud-capturas-bajo-cada-dato.md)

## Objetivo
Rehacer el cuerpo del instructivo con lo que pidió el usuario: separar texto fijo de datos de la reserva, una captura del itinerario y debajo la de iTRAFFIC por cada dato, sumar servicios ocultos (tipo EXCURSION X PAX OCUL), paquetes y restricciones alimenticias (Ficha Operativa ComentAdic1 + reporte Orden de Servicio). Sin nada de hoteles: Latitud no vende hoteles.

## Estado final
Terminado. `Trabajo/Entregables/Instructivo itinerario Latitud.docx` y `.pdf` (10 páginas, 33 figuras), sobrescritos.

## Decisiones y por qué
- Portada y "01 El itinerario" con la captura del menú quedaron tal cual las dejó el usuario. [decisión]
- Mismo formato de marca Softur ("seguí como venís"). [decisión]
- Marcas: recuadro gris punteado "TEXTO FIJO" y números naranjas 1 a 11 para datos de iTRAFFIC. Secciones: 01 itinerario anotado; 02 tabla de textos fijos; 03 datos 1-11 (captura itinerario + debajo captura iTRAFFIC, etiqueta "Sale de la reserva"/"Sale de un maestro"); 04 servicios que no se muestran; 05 restricciones alimenticias. [decisión]
- Se quitó el punto de hoteles. [decisión]

## Mapeo verificado (reserva de prueba OE6798, itinerario id 55056)
1 logo agencia (Maestros › Clientes y Agencias › Logo); 2 pasajero (Encabezado); 3 fecha = In; 4 nombre = Det_rvait › Descripción (se llena con Textgen "Titulo IT" del servicio, valor base); 5 descripción de Cat/Reg; 6 Retira en; 7 Hora; 8 Hora Out; 9 Datos llegada; 10 Base Pax; 11 Textgen del servicio "observaciones voucher itinerario" (Idioma vacío). Los `***` finales no se muestran. [datos] [código]
- Ocultos: tipo de servicio Z1 "EXCURSION X PAX OCUL" (y Z2), descripciones que empiezan con "--", y el título de los paquetes (se muestran sus componentes). [código]
- Restricciones: Reserva › Textgen "Restricciones de salud y alimentación" (Textgen RESERVA 86) → Ficha Operativa ComentAdic1 (config `FICHA_RESTRICCION_RVA`) y Orden de Servicio columna "Restricciones alimentarias" (Ficha Operativa Latitud ▾ › Orden de Servicio). No sale en el itinerario. [código] [datos]

## Archivos, tablas y objetos relevantes (Softur.Serenity)
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/iDet_rvait_SelectBooking.sql` (configs `IT_OCULTAR_Z1_Z2`, `IT_OMITIR_SERV_DESCRIP_GUIONES`, `ITMOSTRARCOMPONENTESPAQUETE`, `OBSERVACIONESITXITEM_05071`, `CATEGORIACONDESCRIPCION_IT`); commit 414212d8ad "Ajustes finales IT Latitud".
- `.../ScriptsBD/Func/ifsp_GetDatosDet_rvait.sql` (Descripción del ítem desde Textgen `ITNAME`+idioma).
- `.../ScriptsBD/Sp/iFichaopern_ListItraffic.sql` (bloque `FICHA_RESTRICCION_RVA`).
- `Softur.Serene.Web/Modules/Reports/Templates/FICHAOPE1_LA02.cshtml` (columna Restricciones alimentarias).
- `AgenciaRow.generated.cs` (IMAGEN1 = logo).

## Errores y cómo se resolvieron
- Textgen del servicio mostraba el valor en ESPAÑOL distinto al itinerario: el itinerario usa el valor base (Idioma vacío).
- Capturas de Ficha y reporte con datos de otros pasajeros/firma: se recortaron para dejar sólo la reserva de prueba.
- No se guardó nada en el iTRAFFIC del cliente.
