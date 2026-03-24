# Semana 5 — Carrito de compras: sesión, base de datos y componente React

**Periodo:** Semana 5 del curso  
**Enfoque:** Implementar el sistema de carrito dual (sesión para usuarios anónimos + base de datos para usuarios autenticados) y el componente interactivo de cantidad.

---

## Objetivos de la semana

- Implementar la clase `Cart` basada en sesión para manejar el carrito sin necesidad de autenticación.
- Crear los modelos `Carrito` e `ItemCarrito` en base de datos.
- Sincronizar ambos sistemas (sesión ↔ BD) al momento del login.
- Construir las vistas y el template del carrito con un componente React para la cantidad.

---

## Actividades por integrante

### Hever (Arquitecto)

- Diseñó la arquitectura dual del carrito:
  - **Sesión (`Cart` en `cart/cart.py`):** permite agregar productos sin estar autenticado. Los datos se guardan en `request.session["cart"]` como un diccionario con claves `"producto_id:talla"`.
  - **Base de datos (`Carrito` + `ItemCarrito` en `cart/models.py`):** persiste el carrito para usuarios registrados. Tiene estados (`activo`, `convertido`, `abandonado`) y se vincula 1:1 con `Usuario`.
- Diseñó la lógica de sincronización que se ejecuta en `CustomLoginView.form_valid()`:
  1. Al hacer login, se lee el carrito de sesión actual.
  2. Se obtiene o crea el `Carrito` de BD del usuario.
  3. Cada item de sesión se agrega a la BD con `db_cart.agregar_item()`.
  4. Cada item de BD se refleja de vuelta a la sesión con `session_cart.add(..., override_cantidad=True)`.
  5. Resultado: ambos sistemas quedan sincronizados, preservando items de ambas fuentes.
- Definió el modelo `Carrito` con el choice `EstadoCarrito`:
  ```python
  class EstadoCarrito(models.TextChoices):
      ACTIVO = 'activo', 'Activo'
      CONVERTIDO = 'convertido', 'Convertido a Orden'
      ABANDONADO = 'abandonado', 'Abandonado'
  ```

### Andrés (Desarrollador — UI/UX)

- Diseñó y maquetó `cart/templates/cart/cart_detail.html` (219 líneas):
  - **Layout grid**: columna principal (items) + columna lateral sticky (resumen).
  - **Cada item muestra**: imagen del producto (72×72), nombre, categoría, talla como badge, precio unitario, selector de cantidad (React), subtotal, botón eliminar con icono SVG de papelera y efecto hover rojo.
  - **Panel de resumen**: subtotal, total con fuente grande (20px, weight 900), botón "Proceder al Pago" (si autenticado) o "Inicia Sesión para Pagar" (si no), y link "Seguir Comprando".
  - **Estado vacío**: icono de carrito SVG dentro de círculo con borde, título "Tu carrito está vacío", descripción y CTA "Explorar Tienda".
- Implementó el **componente React `QuantitySelector`** dentro de `{% block extra_js %}`:
  ```jsx
  function QuantitySelector({ productId, size, initialQty, updateUrl, csrfToken }) {
      const [quantity, setQuantity] = React.useState(initialQty);
      const handleChange = (newQty) => {
          // Crea un form dinámico, lo llena con hidden inputs y lo envía
          setQuantity(newQty);
          const form = document.createElement('form');
          form.method = 'POST';
          form.action = updateUrl;
          // ... submit programático
      };
  }
  ```
  - Los datos se pasan via `data-*` attributes en el HTML (`data-product-id`, `data-size`, `data-quantity`, `data-update-url`, `data-csrf`).
  - Cada contenedor `div#qty-N` se monta con `ReactDOM.createRoot()`.
  - Se usa `{% verbatim %}` para evitar conflictos entre JSX y el template engine de Django.
  - Babel transpila el JSX en el navegador vía CDN (`@babel/standalone`).

### Moisés (Desarrollador — Lógica)

- Implementó la clase `Cart` en `cart/cart.py` (91 líneas):
  - **`__init__(request)`**: inicializa o recupera el carrito de `request.session["cart"]`.
  - **`_make_key(producto_id, talla)`**: genera claves únicas `"id:talla"` para diferenciar el mismo producto en distintas tallas.
  - **`add(producto, talla, cantidad, override_cantidad)`**: agrega o incrementa un item. Si `override_cantidad=True`, reemplaza la cantidad en lugar de sumar. Si la cantidad queda ≤ 0, elimina el item.
  - **`remove(producto, talla)`**: elimina un item por clave.
  - **`update(producto, talla, cantidad)`**: llama a `add()` con `override_cantidad=True`.
  - **`clear()`**: vacía el diccionario de sesión.
  - **`__iter__()`**: consulta los productos reales de la BD, calcula subtotales y genera diccionarios con `producto`, `talla`, `cantidad`, `precio_unitario`, `subtotal`.
  - **`__len__()`**: suma todas las cantidades.
  - **`total` (property)**: acumula los subtotales de todos los items.
- Implementó los modelos de BD en `cart/models.py`:
  - **`Carrito`**: `OneToOneField` a Usuario (nullable para carritos anónimos), `session_key`, `estado`. Propiedades: `total` (suma subtotales), `cantidad_items` (aggregate Sum). Métodos: `agregar_item()`, `remover_item()`, `actualizar_item()`, `limpiar()`.
  - **`ItemCarrito`**: FK a Carrito (CASCADE), FK a Producto (CASCADE), `talla` (choices), `cantidad`, `precio_unitario`. Property `subtotal`. El `save()` auto-asigna `precio_unitario` desde `producto.precio` si no se proporciona. Constraint `unique_together = ['carrito', 'producto', 'talla']`.
- Implementó las vistas del carrito en `cart/views.py`:
  - **`CartDetailView(TemplateView)`**: inyecta `cart_items` (lista iterada del Cart de sesión) y `cart_total`.
  - **`CartAddView(View)`**: recibe `product_id`, `size_id`, `quantity` por POST. Valida que se haya seleccionado una talla, parsea la cantidad, verifica stock disponible consultando `StockPorTalla`, y muestra mensajes de error o éxito.
  - **`CartUpdateView(View)`**: actualiza la cantidad. Si ≤ 0, remueve el item. Valida contra stock disponible.
  - **`CartRemoveView(View)`**: elimina un item por producto + talla.
- Configuró las URLs: `/cart/` (detail), `/cart/add/`, `/cart/update/`, `/cart/remove/`.

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Clase Cart de sesión | `cart/cart.py` | Completado |
| Modelos Carrito e ItemCarrito | `cart/models.py` | Completado |
| Vistas del carrito | `cart/views.py` (4 vistas) | Completado |
| URLs del carrito | `cart/urls.py` | Completado |
| Template del carrito | `cart/templates/cart/cart_detail.html` | Completado |
| Componente React (cantidad) | Dentro de `cart_detail.html` (`{% block extra_js %}`) | Completado |
| Sincronización sesión ↔ BD | `accounts/views.py` (CustomLoginView.form_valid) | Completado |
| Migración de cart | `cart/migrations/0001_initial.py` | Completado |

---

## Decisiones técnicas

1. **Carrito dual (sesión + BD):** esta arquitectura permite que usuarios anónimos usen el carrito (sesión) sin necesidad de registrarse, mientras que los usuarios registrados tienen persistencia permanente (BD). Al hacer login, se fusionan ambos.
2. **React como componente aislado:** en lugar de un SPA completo, se usa React solo para el selector de cantidad (interactividad en tiempo real sin recargar la página). Se monta sobre contenedores `div` con datos inyectados via `data-*` attributes.
3. **`{% verbatim %}`:** necesario para evitar que Django interprete las llaves `{}` de JSX/React como variables de template.
4. **`unique_together` en `ItemCarrito`:** previene duplicados a nivel de BD — un producto solo puede existir una vez por talla en un carrito dado.
5. **Validación de stock en `CartAddView`:** se verifica disponibilidad antes de agregar, pero sin bloquear la fila (el bloqueo real ocurre en el checkout con `select_for_update`).
