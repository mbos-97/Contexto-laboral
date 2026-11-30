# Alta de integración con WhatsApp (Caracol): capturas actuales de Meta y estado del portfolio

- **Fecha:** 2026-11-25
- **Proyecto / cliente:** Caracol (código 00325) — iTRAFFIC, integración con WhatsApp
- **Actualiza a:** [2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta.md](2026-11-25-alta-integracion-whatsapp-caracol-requisitos-meta.md)

## Objetivo
Sumar al alta capturas actuales de Meta Business Suite, tomadas del Facebook de la usuaria, que tiene acceso al portfolio comercial de Caracol.

## Estado final
Terminado. `Trabajo/Entregables/Alta integracion WhatsApp - Caracol (marca Softur).docx` y `.pdf`, ahora con 9 páginas. Se navegó en modo sólo lectura; no se cambió nada en la cuenta. Se abrió el diálogo "Invitar a personas" y se canceló sin enviar.

## Decisiones y por qué
- Capturas agregadas: Información del negocio (identificador del portfolio marcado), Personas (nombres tapados), Invitar a personas (opción Acceso temporal marcada) y Estado de la verificación ("Sin verificar"). [decisión]
- El permiso se llama hoy **"Acceso total"** (no "Control total"); el texto del alta se ajustó. [datos]
- Se recomienda activar **Acceso temporal** al invitar a Softur, para que el acceso venza solo (mitiga el riesgo de la cuenta gmail con acceso total). [decisión]
- Paso nuevo en la verificación: si el Centro de seguridad dice "No es necesario verificar tu organización", la verificación se inicia desde WhatsApp (Meta avisa por correo o notificación al crear la cuenta de WhatsApp), según la ayuda de Meta. [datos] [hipótesis: no se vio el aviso en la práctica]
- Se agregó la estructura nueva de Meta: **cuenta de WhatsApp** (número, nombre visible, calidad, límites) + **cuenta de mensajes** (plantillas y método de pago, una por proveedor). [datos]

## Archivos, tablas y objetos relevantes
- Portfolio comercial "Caracol Turismo" (creado el 08/01/2026): nombre legal CIA LATINA S.R.L, Puerto Iguazú, sitio https://caracolturismo.tur.ar/, identificación fiscal cargada, **Sin verificar**, autenticación en dos pasos exigida a todos (0 de 2 personas la tienen activa), 2 personas con acceso total, **sin cuentas de WhatsApp**. [datos]
- Centro de seguridad de Caracol: "No es necesario verificar tu organización" (no muestra "Iniciar verificación"). [datos]
- El sitio de Caracol muestra "Caracol Internacional Viajes & Turismo – Legajo Nº 11.734" y **no menciona la razón social CIA LATINA S.R.L**. [datos]

## Cambios hechos
- Generador del alta ampliado (scratchpad): `crop.ps1` recorta las capturas, tapa nombres con un bloque Arena y marca en naranja lo importante.

## Errores y cómo se resolvieron
- Las páginas de ayuda y la cuenta no estaban en el navegador integrado — se usó Claude in Chrome con la sesión de la usuaria.
- El Centro de seguridad tiene scroll horizontal en ventanas angostas y la tarjeta de verificación salía cortada — no se usó esa captura; se describe en texto.

## Riesgos
- La dirección cargada en Meta tiene número "0" (O. ANGELELLI Y F. BOGADO 0); si no coincide con la documentación legal, Meta puede rechazar la verificación. [hipótesis]
- Que el nombre visible "Caracol…" no se relacione con CIA LATINA S.R.L si la razón social no aparece en el sitio. [hipótesis]
- El alta muestra datos del negocio de Caracol (es para el propio cliente). [datos]

## Pendientes
- [ ] Pedirle a Caracol que agregue la razón social CIA LATINA S.R.L en el pie del sitio y revise la dirección cargada en Meta — usuaria.
- [ ] Las personas del portfolio tienen que activar la autenticación en dos pasos — Caracol.

## Cómo validar
PDF de 9 páginas: p. 2-3 sección 01 con 3 capturas; p. 4-5 sección 02 con el estado "Sin verificar" y el paso "No es necesario verificar…"; p. 6 con cuenta de WhatsApp / cuenta de mensajes.

## Datos que pueden quedar viejos
- Estado de verificación de Caracol — Sin verificar — (foto al 2026-11-25)
- Cuentas de WhatsApp en el portfolio — ninguna — (foto al 2026-11-25)
