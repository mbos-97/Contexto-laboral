# Verificación de Meta de Caracol: estado al 03/12 y causa confirmada en la ayuda de Meta

- **Fecha:** 2026-12-03
- **Proyecto / cliente:** Caracol (código 00325) — iTRAFFIC, integración con WhatsApp
- **Actualiza a:** [2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta-parte-2.md](2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta-parte-2.md)

## Objetivo
Retomar por qué Caracol no figura verificado en Meta y revisar el estado actual en el Chrome de la usuaria.

## Estado final
Revisado en modo sólo lectura; no se cambió nada en la cuenta. Sigue **Sin verificar**, sin cuentas de WhatsApp y sin cuentas de mensajes. [datos]

## Decisiones y por qué
- Causa: el Centro de seguridad dice "No es necesario verificar tu organización" y no ofrece "Iniciar verificación". La ayuda de Meta (facebook.com/business/help/1095661473946872) dice que, según el producto, el pedido de verificación llega por correo o notificación fuera del Centro de seguridad, y que la Plataforma de WhatsApp Business requiere verificación. Como no hay cuenta de WhatsApp, Meta todavía no la pide. [datos] [hipótesis: la relación causal no se vio en la práctica]
- No usar "Autorizaciones y verificaciones › Verifica tu identidad o una organización › Iniciar verificación": la pantalla la describe como verificación para publicar anuncios. Tampoco Meta Verified, que la ayuda distingue de la verificación del negocio. [datos]
- Corrección de la parte 2: "0 de 2 personas deben activar la autenticación en dos pasos" significa que **a nadie le falta activarla**, no que nadie la tenga. Ese pendiente queda sin efecto. [datos: texto de la pantalla]

## Archivos, tablas y objetos relevantes
- Portfolio "Caracol Turismo": 2 personas con acceso total (una de Softur, activa; la de Caracol figura Inactiva, sin actividad). Última actualización de los datos: 27/02/2026. [datos]
- Sitio caracolturismo.tur.ar (página de inicio): dirección "Av. Obispo Angelelli y Felix Bogado", sin número; no aparece la razón social CIA LATINA S.R.L. En Meta la dirección es "O. ANGELELLI Y F. BOGADO 0". [datos]
- Softur.Serenity: no se consultó.

## Cambios hechos
Ninguno en Meta. Sólo esta memoria y `PROJECT_MEMORY.md`.

## Errores y cómo se resolvieron
- Lectura equivocada del aviso de dos pasos el 25/11 — corregida acá.

## Riesgos
- El "0" de la dirección puede ser relleno por ser una esquina; si la documentación legal dice otra cosa, Meta puede rechazarla. [hipótesis]

## Pendientes
- [ ] Agregar la razón social al pie del sitio y confirmar la dirección contra la documentación legal — Caracol.
- [ ] Crear la cuenta de WhatsApp con la línea elegida y ver si aparece el pedido de verificación — Softur / Caracol.

## Cómo validar
Meta Business Suite › Configuración › Información del negocio (estado), Cuentas de WhatsApp y Centro de seguridad.

## Datos que pueden quedar viejos
- Sin verificar, sin cuentas de WhatsApp ni de mensajes — (foto al 2026-12-03)
