# Verificación de Meta de Caracol: hubo 3 intentos fallidos y sus motivos

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Caracol (código 00325) — iTRAFFIC, integración con WhatsApp
- **Actualiza a:** [2026-12-03-verificacion-meta-caracol-estado-actual.md](2026-12-03-verificacion-meta-caracol-estado-actual.md) (corrige la causa: ahí se dijo que la verificación no se había iniciado)

## Objetivo
Revisar los 3 intentos de verificación que señaló la usuaria.

## Estado final
Motivos relevados en modo sólo lectura; no se reintentó nada.

## Decisiones y por qué
- Los intentos están en Configuración › Autorizaciones y verificaciones › Verifica tu identidad o una organización › Ver detalles › pestaña **Cuentas publicitarias** (cuenta publicitaria de la usuaria de Softur), no en la pestaña Portfolio comercial, que no tiene ninguno. [datos]
- Intento "CARACOL INTERNACIONAL": tipo de documento no aceptado para nombre legal, dirección y teléfono. [datos] Además es el nombre de fantasía, no la razón social. [hipótesis]
- Intento "CIA. LATINA S.R.L" (con punto): no se pudo completar; Meta no da motivo. [datos]
- Intento "CIA LATINA S.R.L": (1) el documento de la dirección no incluye los datos o no coinciden con "OBISPO ANGELELI Y FELIX BOGADO, PUERTO IGUAZU, MISIONES 3370"; (2) el nombre legal no aparece en el sitio web. No objeta el nombre legal ni el teléfono. [datos]
- Documentos que Meta pide ahí: estatuto/certificado de la sociedad, licencia o permiso comercial, carta o extracto bancario; para dirección y teléfono también factura de agua, gas, electricidad o teléfono, a nombre de la razón social. [datos]

## Archivos, tablas y objetos relevantes
- La dirección está escrita de tres formas: "OBISPO ANGELELI Y FELIX BOGADO" (intentos), "O. ANGELELLI Y F. BOGADO 0" (portfolio), "Av. Obispo Angelelli y Felix Bogado" (sitio). [datos]
- Softur.Serenity: no se consultó.

## Cambios hechos
Ninguno en Meta.

## Errores y cómo se resolvieron
- Se concluyó que no había intentos sin abrir el aviso "3 verificaciones asociadas | 3 requieren atención" — revisar siempre las dos pestañas de ese panel.

## Riesgos
- Esa pantalla es para anunciantes: no está confirmado que aprobarla deje verificado el portfolio para WhatsApp. [hipótesis]

## Pendientes
- [ ] Razón social al pie del sitio — Caracol.
- [ ] Conseguir un documento aceptado con CIA LATINA S.R.L y la dirección, y copiar los datos tal cual en Meta — Caracol.
- [ ] Reintentar con esos datos — Softur / Caracol.

## Cómo validar
Abrir la ruta indicada arriba y desplegar cada intento.

## Datos que pueden quedar viejos
- 3 intentos, los 3 requieren atención — (foto al 2026-12-03)
