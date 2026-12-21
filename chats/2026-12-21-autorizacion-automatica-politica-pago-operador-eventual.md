# Autorización de pago automática por política de pago del operador: ¿aplica a eventuales?

- **Fecha:** 2026-12-21
- **Proyecto / cliente:** Softur — iTRAFFIC / Softur.Serenity (consulta general)
- **Actualiza a:** No aplica

## Objetivo
Ubicar el circuito que genera la AUT automática cuando el operador tiene política de pago cargada, y confirmar si funciona al cargar un eventual.

## Estado final
Completo (análisis). Sin cambios en código.

## Decisiones y por qué
- Por código, el eventual entra igual que cualquier ítem: el circuito toma todos los `det_rva` de la reserva por `cod_oper`, sin filtrar por tipo de servicio. `[código]`

## Archivos, tablas y objetos relevantes
- Softur.Serenity (sólo lectura, `git pull` previo): `[código]`
  - Operador › solapa "Politica Pagos" = tabla `Operpag` (`OperadorForm.generated.cs`): Cantdias, Porcentaje, Importefijo, Idhotel, Catcupo, Desde/Hasta.
  - `ReservaService.cs` (línea ~213): al guardar la reserva corre `iReserva_AfterSave`.
  - `ScriptsBD/Sp/iReserva_AfterSave.sql` (~2079): si config `POLPAYMENTBYRULES = .T.` → `ipayment_CreateUpdate` tipo 1 (cliente) y tipo 2 (proveedor) + `iAutoriza_GeneratFromDet_rvapayment`.
  - `ScriptsBD/Sp/ipayment_CreateUpdate.sql`: arma `det_rvapayment`. Tipo 2: importe = SUM(`Det_rvah.Costiphabl`) por ítem (con `PAYMENTXTOTALTSA`: Costiphab+Otrosimpcos); fecha = salida − Cantdias (mínimo fecha de reserva); sólo políticas con Importefijo = 0 y suma de % ≤ 100 por operador. Idhotel/Catcupo/Desde/Hasta se cargan pero no filtran. Excluye ítems con cronograma manual (`porcentaje = 0`).
  - `ScriptsBD/Sp/iAutoriza_GeneratFromDet_rvapayment.sql`: requiere config `AUTOFROMRULES = .T.`; una AUT por operador + fecha + moneda (`autoriza.idreservapayment = idreserva`, Descrip = rva_agcia o "AUTOM DE PAYMENT DET_RVA"), imputada a la reserva (`imputaci`, Detalle "DE PAYMENT"); cada vez borra y regenera las imputaciones y elimina AUT sin imputación ni pagos en OP.
  - Ajuste de Costos (`ReservaDialog.ts` `AjusteCosto()`): agrega un eventual a la grilla de ítems; se genera al guardar la reserva. `[código]`

## Cambios hechos
- Ninguno.

## Riesgos
- La AUT se genera al **guardar la reserva**, no al agregar el ítem a la grilla. `[código]`
- Eventual sin costo (Costiphabl = 0) → cronograma en 0. Política con importe fijo o con % que suman más de 100 → no genera. `[código]`
- Política por hotel, categoría o vigencia no se respeta: aplica a todos los ítems del operador. `[código]`

## Pendientes
- [ ] Si un caso real no genera la AUT: revisar las configs, el operador del eventual, su costo y si el ítem tiene cronograma manual — usuaria.

## Cómo validar
1. Reserva con eventual del operador con política, guardar → Proveedores › Autorizaciones: AUT con descripción = ref. del cliente o "AUTOM DE PAYMENT DET_RVA".

## Datos que pueden quedar viejos
- Lógica de los SP — (foto al 2026-12-21)
