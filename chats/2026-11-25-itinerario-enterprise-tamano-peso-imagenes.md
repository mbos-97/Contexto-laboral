# Itinerario Enterprise (IT Total) — tamaño y peso de imágenes

Fecha: 2026-11-25

## Consulta
Tamaño de imágenes y peso máximo soportado para el formato de itinerario `Travel.Itinerary.Enterprise` (`typeview=itxfull`) instalado en un iTraffic.

## Respuesta
- Campos de imagen de iTraffic que alimentan el itinerario (BannerPage `urlimagen`..`urlimagen4`, Servicio `IMAGENSERVICIO`..10, Ciudades, ItIconImagen, DetRvaImagen) usan `ImageUploadEditor` sin `MaxSize`, `MaxWidth` ni `MaxHeight`: no hay límite de medidas ni de peso propio. `[código]`
- Tope real del servidor: `maxRequestLength` = 1 GB (Web.config) pero `requestLimits` no define `maxAllowedContentLength`, así que rige el default de IIS: 30.000.000 bytes (~28 MB) por archivo. `[código]`
- Medidas de referencia del alta del IT Total: logo 576×208 (~32 KB), banner 3200×800 (~230 KB), íconos 300×300 (~20 KB). `[datos]`
- Recomendación práctica: JPG/PNG livianos, idealmente < 500 KB, para que el itinerario cargue rápido. `[decisión]`

## Softur.Serenity consultado
- `Softur.Serene.Model/Modules/L_Configuraciones/Entities/BannerPageRow.generated.cs`
- `Softur.Serene.Model/Modules/A_Maestros/Entities/ServicioRow.generated.cs`, `CiudadesRow.generated.cs`, `AgenciaRow.generated.cs`
- `Softur.Serene.Model/Modules/L_Configuraciones/Entities/ItIconImagenRow.cs`, `E_Ventas/Entities/DetRvaImagenRow.cs`
- `Softur.Serene.Web/Web.config` (httpRuntime, requestLimits)
