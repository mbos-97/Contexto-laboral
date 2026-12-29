# Agencias a contactar en FITUR 2027 por país (barrido de expositores de Live Connect)

- **Fecha:** 2026-12-29
- **Proyecto / cliente:** Softur — participación en FITUR 2027
- **Actualiza a:** No aplica (complementa [agencias contactadas, parte 3](2026-12-24-agencias-contactadas-fitur-2027-live-connect-parte-3.md))

## Objetivo
Armar un Excel con las agencias receptivas o grandes emisivas de 12 países que exponen en FITUR, sin repetir las que ya están en la planilla de contactadas.

## Estado final
Terminado. Falta que la usuaria defina las dudosas.

## Decisiones y por qué
- Países: Argentina, Bolivia, México, Chile, Perú, Paraguay, Uruguay, República Dominicana, Honduras, Puerto Rico, Panamá y Costa Rica. [decisión]
- Entran receptivos y grandes emisivos (consolidadores aéreos, grupales, mayoristas). No entran las de perfil eventos, MICE o incentivos. [decisión]
- No se repiten las de la planilla de contactadas (versión de Google Drive, más completa que la copia de Entregables). [decisión]
- Un DMC que además hace MICE entra; si MICE es lo principal, va a Dudosas. [hipótesis]
- Mayoristas hoteleros B2B (PriceTravel Connect, HotelDO, DTS) se tomaron como mayoristas. [hipótesis]
- Los clientes actuales de Softur se dejaron, marcados en Observaciones. [hipótesis]

## Archivos, tablas y objetos relevantes
- `Entregables/FITUR 2027 - Agencias a contactar por pais.xlsx`: hojas Agencias, Dudosas y Ya en planilla.
- Live Connect: Expositores › Filtros › País; cada ficha trae "Actividad de la empresa" (Receptivos, Mayoristas, etc.), correo, web y stand. [datos]
- Softur.Serenity: no se consultó (no aplica).

## Cambios hechos
Excel nuevo. En Live Connect y en la planilla de Drive sólo se leyó.

## Errores y cómo se resolvieron
- La raíz de `liveconnect-events.ifema.es` da "Página no encontrada" — hay que entrar con la dirección completa de la edición (`/t/.../editions/.../exhibitors`).
- El filtro de país queda activo al volver al listado — limpiarlo desde Filtros › Limpiar filtros.
- Recorriendo el listado completo, la plataforma dio error en la página 430 de 456 — no se insistió; el filtro de país ya había traído los 458 expositores.

## Riesgos
- Varias fichas no tienen descripción: el perfil sale del rubro declarado o del nombre.
- Bolivia no tiene agencias propias: el único expositor con ese país es "Bolivia".

## Pendientes
- [ ] Definir las 24 dudosas (columna "¿Se suma?") — usuaria.
- [ ] Completar los correos de las 45 agencias que no lo publican — usuaria.

## Cómo validar
Filtrar por país en Live Connect y comparar con la hoja Agencias; el nombre de cada agencia abre su ficha.

## Datos que pueden quedar viejos
- 458 expositores en los 12 países; 133 agencias, 24 dudosas, 21 ya en planilla — (foto al 2026-12-29)
