# Semana 6 — Órdenes, checkout y servicio transaccional

**Periodo:** Semana 6 del curso  
**Enfoque:** Implementar el flujo completo de compra: formulario de checkout, creación de órdenes con validación atómica de stock, detalle de orden y cancelación con restauración de stock.

---

## Objetivos de la semana

- Crear los modelos `Orden` e `ItemOrden` con máquina de estados.
- Implementar `OrdenService` con transacciones atómicas y `select_for_update`.
- Crear el formulario de checkout con validación de datos de envío.
- Desarrollar las vistas de checkout, detalle de orden y cancelación.

---

## Actividades por integrante

### Hever (Arquitecto)

- Diseñó e implementó los modelos de órdenes en `orders/models.py`:
  - **`Orden(TimestampMixin)`**: FK a Usuario (PROTECT), `fecha_orden` (auto_now_add), `monto_total` (DecimalField, editable=False). Máquina de 6 estados:
    ```python
    class EstadoOrden(models.TextChoices):
        PENDIENTE = 'pendiente', 'Pendiente'
        CONFIRMADA = 'confirmada', 'Confirmada'
        PAGADA = 'pagada', 'Pagada'
        ENVIADA = 'enviada', 'Enviada'
        ENTREGADA = 'entregada', 'Entregada'
        CANCELADA = 'cancelada', 'Cancelada'
    ```
  - Campos de envío: `direccion_envio` (TextField), `ciudad`, `codigo_postal`, `telefono_contacto`, `costo_envio`, `numero_rastreo`.
  - Timestamps por estado: `fecha_pago`, `fecha_envio`, `fecha_entrega` (todos nullable).
  - Método `calcular_total()`: suma subtotales de items + costo de envío, actualiza con `update_fields`.
  - Método `marcar_como_pagada()`: cambia estado y registra `fecha_pago`.
  - Método `cancelar()`: valida que no se pueda cancelar si ya fue enviada o entregada, lanza `ValueError`.
  - **`ItemOrden`**: FK a Orden (CASCADE), FK a Producto (PROTECT), `talla`, `cantidad`, `precio_unitario`, `subtotal` (editable=False, calculado en `save()`).
- Implementó `OrdenService` en `orders/services.py` — servicio separado siguiendo SRP:
  - **`crear_desde_carrito(usuario, request, datos_envio)`** con `@transaction.atomic`:
    1. Valida que el carrito no esté vacío.
    2. Calcula costo de envío con `MockShippingCalculator.calculate()` (retorna $15.00 fijo).
    3. Crea la `Orden` con datos de envío del formulario.
    4. Itera items del carrito: para cada uno, bloquea la fila de stock con `StockPorTalla.objects.select_for_update().get(...)`, valida disponibilidad con `esta_disponible()`, decrementa stock con `disminuir()`, y crea el `ItemOrden`.
    5. Calcula el total y marca la orden como pagada.
    6. Limpia el carrito de sesión y de BD (cambia estado a `CONVERTIDO`).
  - **`cancelar_orden(orden)`** con `@transaction.atomic`:
    1. Si ya está cancelada, retorna sin hacer nada.
    2. Itera los items de la orden y restaura el stock con `select_for_update()` + `aumentar()`.
    3. Llama a `orden.cancelar()`.
- Implementó `MockShippingCalculator` como calculadora de envío temporal que retorna un valor fijo de $15.00.

### Andrés (Desarrollador — UI/UX)

- Diseñó y maquetó `orders/templates/orders/checkout.html` (116 líneas):
  - Encabezado con "Finalizar compra / Checkout".
  - Formulario con card de "Datos de envío":
    - `direccion_envio`: textarea de 3 filas, requerido.
    - `ciudad` + `codigo_postal`: en grid de 2 columnas. Ciudad con `pattern="[A-Za-zÀ-ÿ '-]+"` y mensajes personalizados via `oninvalid`/`oninput`. Código postal con `inputmode="numeric"` y `pattern="[0-9]+"`.
    - `telefono_contacto`: input numérico con `maxlength=15`.
    - Errores del formulario Django se muestran en rojo (#b42318) debajo de cada campo.
  - Nota informativa con icono SVG de info: "El costo de envío aproximado será calculado y sumado al total."
  - Botones: "Confirmar y Pagar Orden" (primario) + "Volver al Carrito" (secundario).
- Diseñó `orders/templates/orders/detalle.html` (154 líneas):
  - Encabezado con "Orden #ID" y badge de estado con colores por estado:
    - Cancelada: fondo rojo claro, texto rojo oscuro.
    - Entregada: fondo verde claro, texto verde oscuro.
    - Pagada/Confirmada: fondo negro, texto blanco.
    - Otros: fondo gris con borde.
  - Grid de tarjetas info: Fecha, Dirección de envío, Costo de envío.
  - Tabla HTML de productos: columnas Artículo (nombre + marca), Talla (badge), Cant., Subtotal. Footer con total pagado en fuente grande.
  - Botón "Cancelar orden" con confirmación JavaScript (`confirm()`) y efecto hover rojo. Solo visible si el estado no es `cancelada`.
  - Link "Seguir comprando" como botón primario.
- Integró la sección de órdenes recientes en `accounts/templates/usuarios/perfil.html`:
  - Lista las últimas 5 órdenes del usuario (`user.ordenes.all|slice:":5"`).
  - Cada fila muestra: número de orden, fecha, badge de estado, monto total, flecha de enlace.
  - Si no hay órdenes: mensaje "Aún no has realizado ninguna orden" + CTA "Explorar tienda".

### Moisés (Desarrollador — Lógica)

- Implementó `CheckoutForm` en `orders/forms.py` con validadores personalizados:
  - `solo_numeros_validator`: `RegexValidator(regex=r"^\d+$")` para código postal y teléfono.
  - `solo_texto_ciudad_validator`: `RegexValidator(regex=r"^[A-Za-zÁÉÍÓÚÜÑáéíóúüñ\s'-]+$")` para ciudad (acepta caracteres acentuados).
  - Campos: `direccion_envio` (Textarea), `ciudad`, `codigo_postal` (max 10), `telefono_contacto` (max 15). Todos requeridos.
- Implementó las vistas de órdenes en `orders/views.py`:
  - **`CheckoutView(LoginRequiredMixin, View)`**:
    - GET: renderiza el formulario vacío.
    - POST: valida el formulario. Si válido, llama a `OrdenService.crear_desde_carrito()`. Si `ValueError` (carrito vacío, stock insuficiente): redirige al carrito con mensaje de error. Si excepción inesperada: mensaje genérico de error.
  - **`OrdenDetailView(LoginRequiredMixin, View)`**: filtra por `orden_id` Y `usuario=request.user` para que un usuario solo vea sus propias órdenes.
  - **`CancelarOrdenView(LoginRequiredMixin, View)`**: recibe POST con `orden_id`, llama a `OrdenService.cancelar_orden()`. Muestra mensaje de éxito si se cancela y restaura stock, o error si la orden no puede cancelarse.
- Configuró el admin de órdenes en `orders/admin.py`:
  - `ItemOrdenInline(TabularInline)`: extra=0, subtotal como readonly.
  - `OrdenAdmin`: list_display con id, usuario, fecha, estado, monto, ciudad. Filtros por estado y fecha. Búsqueda por id, username, email. Campos readonly: monto_total, fecha_pago, fecha_envio, fecha_entrega. Inline de ItemOrden.
  - `ItemOrdenAdmin`: list_display completo con subtotal readonly.

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Modelos de órdenes | `orders/models.py` (Orden, ItemOrden) | Completado |
| Servicio transaccional | `orders/services.py` (OrdenService) | Completado |
| Formulario de checkout | `orders/forms.py` (CheckoutForm) | Completado |
| Vistas de órdenes | `orders/views.py` (3 vistas) | Completado |
| URLs de órdenes | `orders/urls.py` | Completado |
| Template de checkout | `orders/templates/orders/checkout.html` | Completado |
| Template de detalle | `orders/templates/orders/detalle.html` | Completado |
| Admin de órdenes | `orders/admin.py` | Completado |
| Migración de orders | `orders/migrations/0001_initial.py` | Completado |

---

## Decisiones técnicas

1. **`@transaction.atomic` + `select_for_update()`:** garantiza que la verificación y decremento del stock sea una operación atómica. Si dos usuarios intentan comprar el último item al mismo tiempo, el segundo recibirá un error de stock insuficiente en lugar de un overselling.
2. **Servicio separado (`OrdenService`):** se aplica el Principio de Responsabilidad Única — la vista solo maneja HTTP y mensajes, mientras que `OrdenService` encapsula la lógica de negocio (creación, validación de stock, sincronización de carritos, cancelación).
3. **`on_delete=PROTECT` en ItemOrden → Producto:** impide borrar un producto que tiene órdenes asociadas, preservando el historial de compras.
4. **`MockShippingCalculator`:** implementación placeholder que retorna un costo fijo de $15.00. Diseñado como clase estática para facilitar su reemplazo futuro por un servicio real de envíos.
5. **Validadores regex en `CheckoutForm`:** validación server-side complementa la validación HTML5 del frontend, protegiendo contra solicitudes directas vía API.
