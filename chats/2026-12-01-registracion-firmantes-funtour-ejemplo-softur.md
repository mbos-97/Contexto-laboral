# Reporte "Registracion Firmantes" (Grupos) — origen y copia con marca Softur

- **Fecha:** 2026-12-01
- **Proyecto / cliente:** Funtour (CL y PY); copia para mostrar a otro cliente
- **Actualiza a:** [2026-12-01-contrato-firma-funtour-ejemplo-anonimizado-parte-2.md](2026-12-01-contrato-firma-funtour-ejemplo-anonimizado-parte-2.md)

## Objetivo
Identificar qué emite "Registracion Firmantes" (botón "Contrato Grupo" del contrato estudiantil) y armar una copia HTML sin datos de Funtour, con logo Softur.

## Estado final
Terminado. `Entregables/Registracion Firmantes - ejemplo.html` (formulario vacío tal como sale, logo Softur embebido).

## Decisiones y por qué
- No es un template cshtml: el ítem tiene `key="CONTRATOAUT2"`, tipo `Softur.Serene.Reports.DinamicReport`. `DinamicReport.cs` lee el reporte de la base; si su `sp` es una URL (o empieza con "/"), reemplaza `{id}` por el contrato y redirige. Acá abre la app SelfAccount: `/<instancia>.SelfAccount/registration?id=<IdContrato>&from=2`. [código] [datos]
- La app SelfAccount no está en el repo Softur.Serenity; el logo sale de `SelfAccount/Agents/<id agente>/images/logo.png` y los estilos de `Agents/<id>/css/styles.css`. [datos]
- El usuario pidió dejar el formulario como sale (vacío), solo tapar lo de Funtour y poner el logo de Softur. Se quitaron logo/nombre APLENO, ids y código de contrato, token y link al PDF de condiciones. [decisión]

## Archivos, tablas y objetos relevantes
- `Softur.Serene.Web/Modules/Reports/DinamicReport.cs` [código]
- Pantalla `M_Estudiantil/Contrato` > diálogo > "Contrato Grupo" > "Registracion Firmantes". [datos]
- Formulario "Registro de Firmantes": Fecha de Alta, Nombre, Apellidos, Dirección, Teléfono, Email, Número de Cédula, casilla de aceptación con link al contrato (PDF de condiciones generales en `upload/condGralFile`), botón Registrarse. [datos]

## Cambios hechos
- Se creó el HTML en Entregables. Nada modificado en el sistema del cliente.

## Errores y cómo se resolvieron
- El contrato de Funtour CL que se abrió tenía la inscripción vencida (muestra aviso de plazo expirado) — el usuario pasó un contrato de Funtour PY con inscripción abierta.
- El enlace se abre en pestaña nueva (form POST a `Report/Download` con target _blank), que el navegador integrado bloquea — se obtuvo la URL de destino con un fetch del mismo POST.

## Riesgos
- Si el contrato tiene la inscripción vencida, la página solo muestra el aviso, no el formulario.

## Pendientes
- No aplica

## Cómo validar
Abrir el HTML: logo Softur y formulario; buscar "funtour", "apleno": nada.

## Datos que pueden quedar viejos
- Key CONTRATOAUT2 → SelfAccount registration — (foto al 2026-12-01)
