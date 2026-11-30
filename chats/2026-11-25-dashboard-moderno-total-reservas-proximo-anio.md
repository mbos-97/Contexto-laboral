# Dashboard moderno: "Total Reservas" sin datos para el próximo año

**Fecha:** 2026-11-25

## Consulta
En el dashboard nuevo (Cuenca), el primer ítem de la izquierda no muestra datos si se elige un rango del año próximo.

## Hallazgo [código]
- Dashboard moderno: `Softur.Serene.Web/Modules/ModernDashboard/` + `App_Data/moderndashboard.config.json` (commits 301bd38fad 18/11, 6e4d7118b5 20/11, edb22bae43 25/11).
- Primer widget del dashboard "Comercial – Reservas y Ventas": `kpi-total-reservas` ("Total Reservas"), SQL `COUNT(r.Idreserva) ... WHERE r.Fec_rva BETWEEN @StartDate AND @EndDate`, sin canceladas.
- Filtra por **fecha de alta de la reserva** (`Fec_rva`), no por fecha del servicio. Las reservas de viajes de 2027 se crearon en 2026, así que un rango 2027 da 0. Lo mismo en las otras tarjetas (5 consultas con `Fec_rva BETWEEN`).
- Defaults (`ModernDashboardDataService.cs`): @StartDate = inicio de mes, @EndDate = hoy, @Status = V.
- Para ver producción futura habría que cambiar la consulta del widget (en la pantalla de configuración del dashboard) a la fecha de servicio (`reserva.Fec_in` / `det_rva.In_`), o agregar un widget aparte.
- El navegador integrado estaba cerrado: no se vio la pantalla de Cuenca; la base del cliente puede tener otra config.
