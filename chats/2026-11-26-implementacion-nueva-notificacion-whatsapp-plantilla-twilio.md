# Cómo implementar una nueva notificación de WhatsApp con plantilla aprobada en Twilio

- **Fecha:** 2026-11-26
- **Proyecto / cliente:** iTRAFFIC (Softur.Serenity), integración WhatsApp — consulta general
- **Actualiza a:** amplía [2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta.md](2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta.md)

## Objetivo
Explicar, según el código, cómo se agregaría una nueva notificación de WhatsApp con una plantilla nueva ya aprobada en Twilio.

## Estado final
Terminado (respuesta en chat, sin documento).

## Decisiones y por qué
- El envío a Twilio no está en el repo: los SP sólo insertan en `MessageWsp` (`Body`, `MovilFrom`, `MovilTo`, `idplantillawsp`, `jsonplantillawsp`) y un proceso externo lo manda. Hay que confirmar con desarrollo que ese proceso usa `idplantillawsp` como ContentSid y `jsonplantillawsp` como variables. [hipótesis]
- La plantilla se registra en `parame` código `TWS1`: `retorno` = clave de búsqueda (idioma `ESPA`/`INGL`, `WS` por defecto, o estado de reserva), `descrip` = id de plantilla de Twilio, `Paramexml` = cuerpo (`URLVARIABLEXXXX` = link del IT, `+XXXENTERXXX` = salto de línea). [código]
- No duplica por reserva + `idparame` (`parentid`), así que una plantilla nueva (otra fila de `parame`) permite un segundo mensaje a la misma reserva. [código]
- Las variables `{{n}}` se arman en JSON hardcodeado por cliente con configs `LFORMATOWSTOLKE` (URL + "19:00HS"), `LFORMATOWSMENDOZA` (sólo URL), `LFORMATOWSPARGVISION` (ESPA 3 variables, INGL 4). Si la plantilla nueva tiene otras variables, hay que tocar el SP. Recomendación: guardar el JSON en `parame` con marcadores (URL, pasajero, reserva, PIN) para no agregar un config por cliente. [código] [decisión]
- Disparadores existentes: (1) Receptivo › Notificaciones (`iNotificaciones_createfromvalident` → `MessageWspProccessFromNotificacion`, por fecha In + comodín/destino/`TODO`/tipo `TR..`); (2) cambio de estado de reserva (`iReserva_AfterSave`: si `parame` `WSPS` tiene el estado en `retorno`, llama con `@tipomensaje` = estado); (3) ficha operativa (`FichaOperativaxMail` / `iFichaopern_ListItraffic` con `COMODINWSP`, default "1-TRF IN"). Un criterio nuevo (p. ej. fecha OUT para encuesta) requiere SP nuevo o parámetro nuevo. [código]

## Archivos, tablas y objetos relevantes
- Softur.Serenity (git pull: Already up to date), `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/`: `MessageWspCreateReserva.sql`, `MessageWspProccessFromNotificacion.sql`, `iNotificaciones_createfromvalident.sql`, `iReserva_AfterSave.sql` (aprox. línea 2108), `FichaOperativaxMail.sql` (aprox. 6600). [código]
- Entidad `Softur.Serene.Model/Modules/N_Varios/Entities/MessageWspRow.cs`; pantalla `Softur.Serene.Web/Modules/N_Varios/MessageWsp/` (sólo CRUD, sin envío). Tablas `MessageWsp`, `MessageWspResponse`, `MessageWspExpenses`, `parame`, `config`, `notificaciones`. [código]

## Cambios hechos
No aplica.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con `WSPXIDIOMA` activo, `@tipomensaje` se pisa con `reserva.oricont`, así que el disparador por estado (`WSPS`) no puede elegir plantilla por estado. [código]
- En `LFORMATOWSPARGVISION` rama INGL falta `set @jsongen=1` (no afecta hoy, la variable no se usa después). [código]
- Sin config `LFORMATOWS...`, `jsonplantillawsp` queda nulo: una plantilla con variables podría fallar en Twilio. [hipótesis]
- Cambiar los SP compartidos afecta a todos los clientes con WhatsApp: probar con `WSPMODOPROD` apagado (va a `MOVILTESTWSP`). [código]

## Pendientes
No aplica.

## Cómo validar
En base de test: cargar la fila `TWS1` nueva, apagar `WSPMODOPROD`, disparar el evento y revisar en `MessageWsp` `idplantillawsp`, `jsonplantillawsp` y `MovilTo`; luego confirmar la entrega en el log de Twilio.

## Datos que pueden quedar viejos
- Configs de formato de variables existentes: `LFORMATOWSTOLKE`, `LFORMATOWSMENDOZA`, `LFORMATOWSPARGVISION` — (foto al 2026-11-26)
