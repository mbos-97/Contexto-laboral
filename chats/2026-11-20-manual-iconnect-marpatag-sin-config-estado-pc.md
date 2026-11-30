# Manual iCONNECT Marpatag — sin Configuraciones ni Pendientes, estado PC

- **Fecha:** 2026-11-20
- **Proyecto / cliente:** Marpatag — iCONNECT
- **Actualiza a:** [2026-11-16-manual-uso-iconnect-marpatag-proceso-reserva.md](2026-11-16-manual-uso-iconnect-marpatag-proceso-reserva.md)

## Objetivo
Quitar los "puntos 10 y 11" del manual y aclarar el estado con que bajan las reservas.

## Estado final
`Entregables/Manual de uso iCONNECT - Venta web B2B - Marpatag (marca Softur).docx` + PDF, 29 páginas, editado sobre la versión de la usuaria:
- "Puntos 10 y 11" = las secciones con marcadores `sec10`/`sec11` (numeradas 09 Configuraciones del sistema y 10 Pendientes desde que se quitó Mis datos). Se quitaron ambas y sus entradas del índice; el manual termina en 08 Mi panel y reservas (Cancelaciones). `[decisión]`
- Las reservas de iCONNECT bajan a iTRAFFIC en estado **PC**, y PC **descuenta cupo**. Se agregó en la sección 02 (Tipo de reserva web) y en la referencia A de la Captura 42. `[decisión]` (dato de la usuaria)

## Softur.Serenity consultado
- `Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/Cupo_Sincronizar_PorReserva.sql` (aparece `IF @Estado IN ('CX','PC','AN')`), `ReservasOL_ConCobro_List.sql`, `ReservasOL_SinCobro48hs_List.sql` (PC como estado no cancelado). No se profundizó: el significado de PC lo dio la usuaria.

## Pendientes
- [ ] Estados LI, FI de la reserva y DC del servicio siguen sin documentar (ya no figuran en el manual).
