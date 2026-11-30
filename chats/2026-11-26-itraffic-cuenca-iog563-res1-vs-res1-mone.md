# iTRAFFIC Cuenca IOG563: total distinto entre RES1 y RES1_MONE

**Fecha:** 2026-11-26

## Consulta
Reserva IOG563 (Cuenca, Idreserva 575913, moneda USD): la liquidación normal (RES1) da USD 7.512,37 y la multimoneda (RES1_MONE) USD 6.792,34.

## Hallazgo [código + datos verificados en Cuenca vía servicio List de Reserva/Det_rva]
- Diferencia USD 720,03 = ítem 021, ENTRADAS PARQUE NAC IGUAZU EXT, 04/11/2026, 32 pax, costo en pesos, venta USD.
- Datos del ítem 021: Venta 1440, ComisionPorciento 50, **Comision 1440** (100% de la venta) pero **Comisionl 720**; det_rvah.Total = 720; det_rvac (concepto 3) Vtabasconc = 0 y Vtabasconcl = 0.
- La comisión de 1440 se descontó entera de los conceptos (Rate.Engine ComisionPorcientoService.cs l.~93-104: resta data.Comision proporcional a cada det_rvac) → conceptos en 0. La cabecera quedó en 720.
- SP `getReportDataReserva`: RES1 imprime línea con total del ítem (720) y TOTAL NETO = `reserva.total` (`@r_total_rva`, l.2906) = 7512,3697. RES1_MONE arma línea, gravados/exento/IVA y total por moneda desde det_rvac (SUM Vtabasconcl+Vtaimpconcl por Monedaventa, l.2448-2596) → ese ítem suma 0.
- Hipótesis previa (columnas "l" en 0 sólo en moneda de ítem) era incorrecta: ambas columnas de concepto están en 0.

## Respuesta
El multimoneda dice 6.792,34 porque el ítem 021 tiene la comisión del 50% grabada inconsistente (1440 en vez de 720), lo que dejó sus conceptos en 0. Solución sugerida: abrir el ítem 021, volver a aplicar la comisión 50% (o sacarla y ponerla de nuevo) y grabar para que recalcule conceptos; luego regenerar ambos reportes. Si se repite, reportar a desarrollo como bug de ComisionPorciento.

## Seguimiento: ¿de dónde salió la comisión? [código + datos]
- El ítem 021 tiene `ValorALlegar = 720` (también 034 = 9 y 035 = 18, que explican sus comisiones negativas). El 015 (03/11) no tiene valor a llegar.
- Rate.Engine `ValorAllegar/ValorAllegarService.cs` (ProcessSingleInCurrentCurrency): ComisionPorciento = 100 - ValorALlegar*100/(Total - Comision) = 100 - 720*100/1440 = 50 %, y llama a ComisionPorcientoService, que resta la comisión de los conceptos det_rvac.
- [hipótesis] Comision 1440 = 720 x 2: el valor a llegar/comisión se aplicó dos veces (el 2.º pase restó otros 720 a conceptos que ya estaban en 720 → 0, y acumuló la comisión), mientras Total/Comisionl quedaron en 720. No se pudo ver quién ni cuándo (sin auditoría consultada).
