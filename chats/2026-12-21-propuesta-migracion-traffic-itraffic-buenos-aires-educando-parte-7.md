# Propuesta migración TRAFFIC a iTRAFFIC (Buenos Aires Educando) — capacitación separada y requerimientos técnicos

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Migración de clientes TRAFFIC a iTRAFFIC — Buenos Aires Educando
- **Actualiza a:** [2026-12-18-propuesta-migracion-traffic-itraffic-buenos-aires-educando-parte-6.md](2026-12-18-propuesta-migracion-traffic-itraffic-buenos-aires-educando-parte-6.md)

## Objetivo
Que queden 20 hs de capacitación y 20 hs de implementación, y agregar los requerimientos técnicos de la propuesta de IT Travel Services.

## Estado final
Completo: Word y PDF de 7 páginas, en Entregables y en `Desktop/CLIENTES/BUENOS AIRES EDUCANDO` (la usuaria movió el documento a esa carpeta).

## Decisiones y por qué
- Proceso de Implementación vuelve a 8 etapas: 5. Implementación (20 hs, acompañamiento intensivo y dedicado en la puesta en marcha) y 6. Capacitación (20 hs, capacitación virtual del equipo + material de autocapacitación); reparametrización sigue en la etapa 4. [decisión]
- Nota (*) de Inversión: "20 hs de implementación y 20 hs de capacitación incluidas". La usuaria la había dejado en "20 hs de implementación." en su copia; se volvió a sumar la capacitación por este pedido. [decisión]
- Se agregó la sección "Requerimientos Técnicos" igual a la de IT Travel Services (hardware virtual 8 vCPU · 8 GB vRAM · 160 GB SSD +200 GB backup; red IP fija o firewall/proxy reverso · 10 Mbit/seg · 4 TB/mes; Windows Server 2019+ · IIS · SQL Server 2019+; SSL · monitoreo 24x7 · backup IIS y BD), a cargo del cliente. [decisión]
- Consideraciones Generales: condición 1 vuelve a remitir a Requerimientos Técnicos y suma la base de TRAFFIC. [decisión]

## Archivos, tablas y objetos relevantes
- `Desktop/CLIENTES/BUENOS AIRES EDUCANDO/Propuesta comercial - Migración TRAFFIC a iTRAFFIC - Buenos Aires Educando.docx` y `.pdf` (se sobrescribieron con esta versión).
- Fuente de requisitos: `Desktop/CLIENTES/IT TRAVEL SERVICES/Propuesta_Comercial- ITRAVEL SERVICES.pdf`, página 6 (misma tabla que el modelo 100% Patagonia).
- Softur.Serenity: no se consultó.

## Cambios hechos
- Fila de Capacitación restaurada en la tabla de proceso; sección Requerimientos Técnicos antes de Consideraciones Generales.

## Errores y cómo se resolvieron
- Ninguno.

## Riesgos
- Los requerimientos técnicos ponen la infraestructura a cargo del cliente, mientras la propuesta dice "exclusivamente en modalidad hosting"; puede leerse contradictorio si el hosting lo da Softur. [hipótesis]
- La página 6 queda casi vacía (sólo "No incluido") porque Inversión empieza en página nueva. [datos]

## Pendientes
- [ ] Confirmar quién provee el hosting y si el abono de USD 300 lo incluye — usuaria.

## Cómo validar
Abrir el PDF: página 4 con 8 etapas (5 Implementación 20 hs, 6 Capacitación 20 hs); página 5 con Requerimientos Técnicos.

## Datos que pueden quedar viejos
- Setup USD 1.200, soporte USD 300, sin IVA — (foto al 2026-12-21)
