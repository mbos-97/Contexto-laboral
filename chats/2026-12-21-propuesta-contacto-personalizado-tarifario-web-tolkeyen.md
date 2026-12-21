# Propuesta comercial: contacto personalizado en el Tarifario Web (Tolkeyen)

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Tolkeyen Patagonia — iTRAFFIC + Tarifario Web (iTraffic_Tolkeyen.PriceList)
- **Actualiza a:** No aplica. Plantilla: [propuesta Eurovips](2026-12-11-propuesta-acompanamiento-presencial-eurovips.md) (portada modelo 100% Patagonia).

## Objetivo
Armar la propuesta con marca Softur para que la solapa "Contacto" del Tarifario Web muestre los ejecutivos asignados al cliente que inicia sesión.

## Estado final
Terminado: Word y PDF de 3 páginas, revisados página por página. Falta que la usuaria lo revise y lo envíe.

## Decisiones y por qué
- Dos campos nuevos en Contacto Clientes › solapa "Datos de logueo", debajo de "Vendedor Preferente" (la usuaria lo llamó "VENDEDOR asociado"): "Ejecutivo asignado tarifario" y "Ejecutivo asignado tarifario 2". `[decisión]`
- La solapa Contacto del tarifario muestra una tarjeta por ejecutivo, con datos del ABM Vendedor. `[decisión]`
- Precio USD 300 + IVA. No se indicaron forma de pago ni plazo, así que no figuran. `[decisión]`
- Recuadro "Importante": imágenes ilustrativas; se hace según conveniencia técnica. `[decisión]`
- Sin sección de confidencialidad/hosting: no se sabe quién aloja la base de Tolkeyen. `[hipótesis]`
- Las maquetas usan como ejemplo a Rocío Ricarte y Matías Tarela (ya publicados en la página de contacto). `[datos]`

## Archivos, tablas y objetos relevantes
- `Entregables\Propuesta comercial - Contacto personalizado Tarifario Web - Tolkeyen (marca Softur).docx` y `.pdf`.
- Softur.Serenity (git pull hecho):
  - `Softur.Serene.Model/Modules/E_Ventas/Entities/ContactoRow.generated.cs` — tabla Contacto, ya tiene `Cod_vdor` (FK Vendedor) = "Vendedor Preferente".
  - `Softur.Serene.Model/Modules/A_Maestros/Entities/VendedorRow.generated.cs` — columnas: Cod_vdor, Abrev_vendedor, Apellido, Nombre, Comision, Tipo_ven, Zona, Cargo, Sucursal. El email sale de `parame` `MAIV` (retorno = Abrev_vendedor). **No hay teléfono ni WhatsApp**: el texto dice que lo que falte se agrega en el desarrollo. `[código]`
- La página de contacto del PriceList (`page?v=contact/`) está hecha a mano (tarjetas `.contacto-card` fijas); su código no está en Serenity. `[datos]`

## Cambios hechos
- Capturas: en pestañas propias de Chrome se modificó sólo el DOM en pantalla (nada guardado) para agregar los dos campos con etiqueta NUEVO y armar la solapa "Tus ejecutivos asignados".
- Generador PowerShell (pwsh): toma la portada del docx de Eurovips, cambia subtítulo/fechas/cliente y arma el cuerpo. PDF con Word por COM.

## Errores y cómo se resolvieron
- iTRAFFIC Tolkeyen (`https://itraffic.dyndns.org/iTraffic_Tolkeyen/`) pedía login en la pestaña propia; la usuaria inició sesión ahí (usuario MODOTEST). No se ingresan contraseñas.
- `save_to_disk` de Chrome guarda a la escala pedida: sacar la captura con `scale: 1`.

## Riesgos
- Si el ejecutivo no tiene teléfono cargado, la tarjeta saldría incompleta (dato hoy inexistente en el ABM).
- No se definió qué ve una agencia sin ejecutivos asignados.

## Pendientes
- [ ] Revisar y enviar la propuesta a Tolkeyen — usuaria.

## Cómo validar
PDF: p. 1 portada TOLKEYEN PATAGONIA (21/12/26, válida hasta 21/01/27); p. 2 sección 01 + captura iTRAFFIC; p. 3 captura tarifario, recuadro Importante, 02 Costos USD 300 + IVA, 03 aceptación.

## Datos que pueden quedar viejos
- Precio USD 300 + IVA; validez 21/01/27 (foto al 2026-12-21).
