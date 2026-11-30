# iTRAFFIC: aviso "Confirmar Grabación Forzada" por paquete con componentes faltantes

**Fecha:** 2026-11-25

## Consulta
Al eliminar un ítem (excursión) de un paquete cargado en la reserva, al guardar aparece "ATENCIÓN: La reserva tiene paquetes o servicios con componentes faltantes… Faltan: …". ¿Hay configuración para evitarlo sin recargar todos los ítems?

## Hallazgo [código]
- Mensaje generado en SP `Itraffic_ValidEntWarning` (Softur.Serene.Model/Migrations/DefaultDB/ScriptsBD/Sp/Itraffic_ValidEntWarning.sql, l.188-246), entidad 'reserva'.
- Compara `det_paq` del paquete (det_rva Ts PA, o SE con idpaquete vía cost_ser) contra componentes en `det_rva` con mismo Iddet_paq y Borrado=0.
- **No tiene config que la apague** (a diferencia de LVALHOTELCERRADO2 o IT_VALIDARENTABILIDAD del mismo SP).
- Es advertencia, no bloqueo: ProcesWorker.cs lanza "WarningConfirmation"; Common/SignalR/SignalR.ts muestra el confirm; "Sí" activa forzado (MProcesosService.ActivateConfirmation) y regraba. No recarga ni "recostea" ítems.

## Respuesta
No hay configuración; presionar "Sí" guarda la reserva sin el componente quitado (no hay que recargar nada). El aviso vuelve en cada guardado mientras falte el componente. Alternativa [hipótesis]: dejar el ítem y cancelarlo (estado NO) en vez de borrarlo, porque la validación sólo mira Borrado.
