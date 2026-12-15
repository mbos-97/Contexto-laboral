# Propuesta comercial WS iTRAFFIC — Bariloche Experience (marca Softur)

**Fecha:** 2026-12-15
**Cliente:** Bariloche Experience
**Base:** propuesta WS iTRAFFIC de TSA ya pasada a la marca ([chats/2026-12-15-propuesta-ws-itraffic-tsa-marca-softur.md](2026-12-15-propuesta-ws-itraffic-tsa-marca-softur.md)).

## Pedido
Adaptar la propuesta de TSA a Bariloche Experience. Para este cliente, el Web Service se usa para **obtener datos de las reservas cargadas en iTRAFFIC** (sólo consulta, sin alta de reservas). Además había que revisar toda la documentación vinculada.

## Qué se hizo
- Entregable: `Entregables/Propuesta comercial - WS iTRAFFIC - Bariloche Experience (marca Softur).docx` + `.pdf` (3 páginas).
- Portada:
  - banda "BARILOCHE EXPERIENCE";
  - producto "— Web Service iTRAFFIC —";
  - fecha 15/12/2026, válida hasta 15/01/27;
  - autor tomado del original.
- Objetivo reescrito para consulta: el WS permite obtener datos de las reservas cargadas en iTRAFFIC. El cliente se encarga de la integración, del consumo y del procesamiento de esos datos.
- Sección 02: queda sólo el link al manual del programador (MANUALWEBSERVICESBRIDGEv2_4_7.V4). **Se quitó el link "Esquema-llamadas-webservices"** por dos motivos:
  - describe el alta de reservas (AddEvent → makeBudget → getBudget → CvtBooking → getBooking);
  - expone credenciales reales de otro cliente y contactos internos.
- Costos (USD 1200, 60/40), plazos (20–30 días), soporte, aceptación, lugar y confidencialidad: iguales a la versión TSA.

## Revisión de la documentación
- **Manual Bridge (52 págs., marzo 2024).**
  - Cubre consulta y escritura.
  - Métodos de consulta útiles: getBookingList, getBooking, getBudgetList/getBudget, get*Fare con bookingid, getAirlineList, getCountryList y PullBookingsIdsByModified (por fechas).
  - También trae métodos de escritura (addEvent, makeBudget, convertToBooking, pasajeros, RequestVoucher, CancelBooking), un proceso de certificación hotelera y usuarios/claves de ejemplo.
- Antecedente de Zona Patagonia: getBookingList vino vacío para el usuario WS, y getBooking no trae cel/mail del pasajero ni la hora de la Ficha Operativa.

## Fuentes
- Documentos: original TSA (CLIENTES/TSA), paquete de marca de Contrastes y los 2 PDF de Dropbox.
- Softur.Serenity **no** se consultó: el código del Bridge no está en ese repo.
