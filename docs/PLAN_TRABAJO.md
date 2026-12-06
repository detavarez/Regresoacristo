# Plan de trabajo — revisión de listas y datos (2026-12-04)

Origen: David pidió revisar todas las páginas buscando listas que se usan pero no tienen pantalla para crear, editar o borrar, y datos que se capturan y se pierden. Se ejecuta en este orden de prioridad. Marcar [x] al terminar y anotar la versión.

## Prioridad 1 — Contabilidad correcta
- [x] 1. (hecho, Ver-091) Cajas por método de pago. Hoy el libro solo conoce 3 cajas: Efectivo -> 1001, nombre con "CashApp" -> 1005, cualquier otro -> 1002 (banco). Un método nuevo ("Tarjeta personal", "de bolsillo", Zelle, cheque) descuenta del banco aunque no salió de ahí. Solución: cada método de pago lleva su cuenta contable (columna `cuenta_codigo` en `metodos_pago`), editable en Administración > Métodos de pago; el libro y la conciliación la usan; sin asignar = comportamiento actual. (Un gasto de bolsillo propio se resuelve creando una cuenta de Pasivo, ej. "Por reembolsar", y asignándola a ese método.)

## Prioridad 2 — Datos que se capturan y se pierden
- [x] 2. (hecho, Ver-092) MobileCash: "Servicio" y "Proyecto" se guardan en el registro pero no pasan a la transacción. Guardarlos en `transacciones.servicio` y `transacciones.proyecto` al aprobar, mostrarlos en el detalle de aprobación y en el comprobante.

## Prioridad 2b — Pedidos nuevos de David (2026-12-04)
- [x] A. Punto rojo parpadeante arriba a la derecha de Finanzas y de Aprobaciones con el número de pendientes (ya existe desde Ver-090; más el botón flotante "Por aprobar N"). Si no se ve: recargar la página para cargar la versión nueva.
- [x] B. (hecho, Ver-093) Alerta persistente cada vez que se reciben fondos (pagos entrantes y registros de MobileCash que no sean gastos), una sola vez por cada registro, con interruptor para activar o desactivar desde la barra superior del programa (campana).

## Prioridad 3 — Listas fijas que necesitan pantalla de administración
- [x] 3. (hecho, Ver-094 y MobileCash M021) Tipos de ofrenda (con su cuenta de ingreso: Misiones 4006, Construcción 4007, demás 4002) y Propósitos de donación: pasan a una tabla `listas_catalogo` administrable en Administración > Catálogos, usada por el programa y por MobileCash. Se siembran con los valores actuales (nada cambia al inicio).
- [x] 4. (hecho, Ver-095) Depósitos: el método debe salir del catálogo de Métodos de pago (hoy es una lista fija).
- [x] 5. (hecho, Ver-094; la prioridad del seguimiento se queda fija porque ordena y colorea) Seguimiento pastoral (tipo), Anuncios (categoría) y Baja de miembro (motivos): misma tabla `listas_catalogo` y misma pantalla.

## Prioridad 4 — Cosas difíciles de encontrar
- [x] 6. (hecho, Ver-095) Categorías de gasto: tarjeta en Administración y enlace desde el formulario de Gasto hacia el Catálogo de Cuentas (hoy solo está en Finanzas > Avanzado).

## Fuera del plan (ya están bien o es intencional)
Fondos, Ministerios y Tipos de servicio se crean y editan, y solo se desactivan (no se borran). Estados, roles, frecuencias, tipos de cuenta y parentescos son fijos por diseño.

## Pendiente de decidir con David (no se hace sin su respuesta)
- Campo "Servicio" dentro de las formas de Diezmo y Ofrenda del programa principal (hoy no existe; el punto 2 solo lo guarda cuando viene de MobileCash).
- Seguimiento de reembolsos (devolver dinero a quien pagó de su bolsillo).
