# Comprobante de entrega: Interfaz Caja de Hoteles de Eurovips (API Drawbridge)

- **Fecha:** 2026-11-18
- **Proyecto / cliente:** Softur — interfaz de hoteles, cliente Eurovips

## Objetivo
Armar el comprobante de entrega del conector de Softur contra la "Caja de Hoteles" de Eurovips, sin mucho detalle, e indicar qué podría faltar.

## Estado final
Terminado (versión 1, 2 páginas, .docx y .pdf). Falta que la usuaria lo valide con el desarrollador.

## Decisiones y por qué
- Formato de comprobante vigente (ver [2026-11-02-comprobante-entrega-descarga-multiple-facturas-tolkeyen-parte-2.md](2026-11-02-comprobante-entrega-descarga-multiple-facturas-tolkeyen-parte-2.md)): portada con texto de aceptación, después 01 Esquema funcional (flujo Eurovips → Conector Softur → Caja de Hoteles → Proveedores, armado como tabla), 02 Métodos desarrollados, 03 Trabajo realizado, 04 A tener en cuenta. `[decisión]`
- Encabezado de páginas: "Interfaces / Comprobante de entrega" (no iTRAFFIC: no se confirmó que el consumidor sea iTRAFFIC). `[decisión]`

## Archivos, tablas y objetos relevantes
- `Entregables/Comprobante de entrega - Interfaz Caja de Hoteles - Eurovips (marca Softur).docx` y `.pdf` (paquete OOXML del comprobante Tolkeyen).
- Documentación del API: "Drawbridge API — Documentación técnica para integración Smart" v1.0 (2026-05-05), API 0.1.0, compartida por Dropbox. `[datos]`
  - Drawbridge es una capa B2B de Eurovips con contrato HTTP único; por debajo, Hoteles = Red Turística, Circuitos = SpecialTours. 20 endpoints (Circuits 8, Hotels 5, Bookings 6, Health 1). Autenticación con header `X-API-Key`, scopes por dominio, `Idempotency-Key` recomendado en book y cancel, sin CORS (server-to-server). Entornos TEST y PROD; el pase a PROD se coordina al validar en TEST.
  - Métodos hechos por Softur (según el desarrollador): SEARCH = `POST /api/v1/hotels/search`, BOOKING = `POST /api/v1/hotels/book`, GETBOOKING = `GET /api/v1/bookings/{id}`, CANCEL = `PUT /api/v1/bookings/{id}/cancel`. `[datos]`
  - No implementados (según lo informado): `hotels/cities`, `hotels` (listado), `hotels/{code}`, `bookings/{id}/cancellation-fees`, `vouchers`, `invoices`, `invoices/pdf` y todo el dominio Circuits. `[datos]`
- Softur.Serenity: se hizo `git pull` y se buscó "drawbridge" en el repo y en el log: sin resultados; el conector no está en ese repo.

## Cambios hechos
- Sólo se generaron los documentos. Sin cambios en Softur.Serenity.

## Riesgos
- El destino del search es un id numérico de ciudad (`destination`); si el conector no consume `hotels/cities`, hay que confirmar de dónde sale ese código. `[datos]`

## Pendientes
- [ ] Confirmar con el desarrollador: sistema que consume el conector, cómo se resuelve el código de destino, uso de `Idempotency-Key`, evidencia de pruebas en testing (bookingId de prueba) y si se necesitan gastos de cancelación / vouchers — usuaria.

## Cómo validar
1. Abrir el PDF: página 1 portada estándar; página 2 con las secciones 01 a 04.

## Datos que pueden quedar viejos
- Versión de la API 0.1.0 y ambiente testing — (foto al 2026-11-18)
