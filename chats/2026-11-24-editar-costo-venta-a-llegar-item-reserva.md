# Editar Costo / Valor a llegar en un ítem de reserva ya grabado (tarifa en 0)

## Objetivo
Saber por qué, después de traer una tarifa en 0, no se puede cargar costo y venta a llegar en el ítem, y qué configuración lo habilita.

## Estado
Respondido desde el código. No se verificaron las configuraciones de la base del cliente.

## Hallazgos `[código]`
- Cuando el ítem ya está grabado (`!isNew()`), `updateInterface` pone la solapa del ítem en sólo lectura y habilita algunos campos uno por uno.
- **Costo a llegar:** se puede editar sólo con la config `EDITCOSTOLLEGAR` = .T. (también habilita la moneda del costo). Sin esa config queda bloqueado.
- **Valor a llegar:** se puede editar salvo que `EDITVALALLEGARDETRVA` = .T. (el nombre es engañoso: en .T. lo bloquea).
- Otros bloqueos: ítems de ticket (`Descrip2` empieza con TKT) salvo `IT_DETRVAWITHTKTEDIT` = .T.; `IT_NOCHANGEVENTA` con el ítem en estado OK; `BLOQUEARVALORALLEGAR_EN_ITEMFACTURADO` si el ítem ya está facturado; `BLOQUEARCOSTOALLEGAR_EN_FACTURAPROV` si el operador ya tiene factura de proveedor; el tilde "calcula venta" desmarcado bloquea Valor a llegar.

## Fuentes consultadas (Softur.Serenity)
- Softur.Serene.Web/Modules/E_Ventas/Det_rva/Det_rvaEditorDialog.ts (`updateInterface`, ~L1760-1810; bloqueos ~L4680-4700; IT_NOCHANGEVENTA ~L4926; `updateUICalcVenta`)
