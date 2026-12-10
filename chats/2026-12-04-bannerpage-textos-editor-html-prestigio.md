# BannerPage: cargar código HTML en los editores de textos (Prestigio)

- **Fecha:** 2026-12-04
- **Proyecto / cliente:** Prestigio — iTRAFFIC, BannerPage (textos del banner)
- **Actualiza a:** No aplica. Relacionada: [2026-12-03-novedades-tolkeyen-html-cerro-castor-parte-2.md](2026-12-03-novedades-tolkeyen-html-cerro-castor-parte-2.md)

## Objetivo
Saber si en "Texto boton banner", "Texto titulo banner", etc. se puede pegar código fuente HTML, como en Observaciones Pricelist.

## Estado final
Consulta respondida leyendo código. No se probó en el sistema ni en la web del cliente.

## Decisiones y por qué
- Se puede: la solapa Editar es un cuadro de texto plano que guarda el código tal cual, sin filtrarlo (a diferencia del CKEditor de Observaciones Pricelist). [código]
- No usar "Convertir a HTML" si ya se pegó código: agrega `<p>` y `<br>`. [código]
- Se recomienda HTML con estilos en línea, en la descripción detallada (104) y no en el botón (101). [hipótesis]
- Que se vea con formato depende de que la web que consume el banner interprete HTML; esa web no está en el repo revisado. [hipótesis]

## Archivos, tablas y objetos relevantes
- Softur.Serenity: `Modules/L_Configuraciones/Textgen/TextgenEditor.ts` (editor; config `IT_TEXTGENHTML` lo activa, `IT_TEXTGENXIDIOMA` agrega el idioma), `BannerPageForm.generated.cs`, `ScriptsBD/Sp/BannerPage_Select.sql`, `Sp_Configs/BannerPageConfig.sql` (101 botón, 102 título, 103 subtítulo, 104 descripción detallada), tablas `Textgen` y `Textgenxidioma` (`Valortext` tipo text). [código]

## Cambios hechos
Ninguno en el sistema.

## Errores y cómo se resolvieron
No aplica.

## Riesgos
- Con la config `BANNER_PRESTIGIO_TITULOS` = .T., el SP devuelve como detalle (104) el texto del botón (101) cortado en la primera coma o punto, e ignora lo cargado en 104. HTML en el botón quedaría cortado. No se verificó si está activa en Prestigio. [código]
- Los textos se guardan por idioma: hay que cargar el código en cada uno. [código]

## Pendientes
- [ ] Probar con un banner si la web de Prestigio interpreta el HTML — comercial.

## Cómo validar
Pegar un código corto en Editar, mirar Vista Previa, guardar y ver el banner en la web.

## Datos que pueden quedar viejos
No aplica.
