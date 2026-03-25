# Funcionalidades Interesantes

Esta página describe las 4 funcionalidades más destacadas del proyecto UNLABELED, indicando en qué archivos están implementadas y desde qué línea exacta arranca cada una.

---

## 1. Checkout atómico con validación de stock y prevención de overselling

**Descripción**

Al confirmar una orden, el sistema bloquea los registros de stock a nivel de base de datos usando `select_for_update()` antes de descontarlos. Esto garantiza que si dos usuarios intentan comprar el mismo producto al mismo tiempo, ninguno pueda comprar más unidades de las disponibles. Si el stock es insuficiente para cualquier ítem del carrito, toda la operación se cancela sin dejar datos a medias gracias a `@transaction.atomic`.

**Archivo:** `orders/services.py`
**Línea de inicio:** línea 18

```python
# orders/services.py — línea 18
@staticmethod
@transaction.atomic
def crear_desde_carrito(usuario, request, datos_envio):
    ...
    stock = StockPorTalla.objects.select_for_update().get(  # línea 48
        producto=producto_obj,
        talla=talla
    )
    if not stock.esta_disponible(cantidad_req):             # línea 53
        raise ValueError(...)
    stock.disminuir(cantidad_req)                           # línea 59
```

---

## 2. Carrito dual: sesión + base de datos

**Descripción**

El proyecto implementa dos representaciones del carrito que conviven. `Cart` (sesión) es la que se usa activamente durante la navegación — es rápida y no requiere base de datos. `Carrito` (BD) es la representación persistente vinculada al usuario. Cuando un usuario anónimo hace login con items en su carrito, estos se sincronizan automáticamente hacia la base de datos, preservando la intención de compra.

**Archivos y líneas de inicio:**

- Carrito de sesión → `cart/cart.py` — línea 5
- Carrito persistente (modelo) → `cart/models.py` — línea 7
- Sincronización anónimo → BD en el login → `accounts/views.py` — línea 23

```python
# cart/cart.py — línea 5
class Cart:
    SESSION_KEY = "cart"

    def __init__(self, request):
        self.session = request.session
        cart = self.session.get(self.SESSION_KEY)
        if not cart:
            cart = self.session[self.SESSION_KEY] = {}
        self.cart = cart
```

```python
# accounts/views.py — línea 23 (sincronización en login)
class CustomLoginView(LoginView):
    def form_valid(self, form):
        session_cart = Cart(self.request)
        if len(session_cart) > 0:
            db_cart, _ = Carrito.objects.get_or_create(usuario=user, ...)
            for s_item in session_cart:
                db_cart.agregar_item(s_item['producto'], s_item['talla'], s_item['cantidad'])
```

---

## 3. Soft delete y activación/desactivación de productos

**Descripción**

Los productos nunca se eliminan físicamente de la base de datos. En su lugar, se marcan como eliminados (`is_deleted=True`) mediante `SoftDeleteMixin`, lo que permite recuperarlos si es necesario. Adicionalmente, `ActivableMixin` permite activar o desactivar un producto sin eliminarlo, controlando su visibilidad en la tienda. El modelo expone tres managers distintos según el contexto de consulta: `objects` (excluye eliminados), `activos` (solo activos y no eliminados), y `all_objects` (todos sin filtro).

**Archivos y líneas de inicio:**

- Mixins abstractos → `core/models.py` — línea 1
- Aplicación en Producto → `products/models.py` — línea 41
- Managers → `core/managers.py` — línea 1

```python
# products/models.py — línea 41
class Producto(TimestampMixin, SoftDeleteMixin, ActivableMixin, models.Model):
    ...
    objects     = SoftDeleteManager()   # excluye is_deleted=True
    activos     = ActiveManager()       # solo activo=True
    all_objects = models.Manager()      # sin filtros
```

```python
# core/models.py — línea 13
class SoftDeleteMixin(models.Model):
    is_deleted = models.BooleanField(default=False)
    deleted_at = models.DateTimeField(null=True, blank=True)

    def delete(self, ...):
        self.is_deleted = True
        self.deleted_at = timezone.now()
        self.save(update_fields=['is_deleted', 'deleted_at'])

    def restore(self):
        self.is_deleted = False
        self.deleted_at = None
        self.save(update_fields=['is_deleted', 'deleted_at'])
```

---

## 4. Stock gestionado por talla con restauración automática al cancelar

**Descripción**

El stock no se maneja a nivel de producto sino a nivel de producto + talla, mediante el modelo `StockPorTalla`. Cada combinación producto/talla tiene su propio contador de unidades disponibles. Cuando se confirma una orden, el stock de cada talla se descuenta atómicamente. Si la orden se cancela posteriormente, el stock de cada ítem se restaura automáticamente, también de forma atómica con `select_for_update()` para evitar condiciones de carrera.

**Archivos y líneas de inicio:**

- Modelo de stock → `products/models.py` — línea 110
- Descuento al confirmar orden → `orders/services.py` — línea 48
- Restauración al cancelar → `orders/services.py` — línea 85

```python
# products/models.py — línea 110
class StockPorTalla(models.Model):
    producto = models.ForeignKey(Producto, ...)
    talla    = models.CharField(max_length=5, choices=Talla.choices)
    cantidad = models.PositiveIntegerField(default=0)

    def disminuir(self, cantidad):          # línea 139
        if cantidad > self.cantidad:
            raise ValueError(...)
        self.cantidad -= cantidad
        self.save(update_fields=['cantidad'])

    def aumentar(self, cantidad):           # línea 135
        self.cantidad += cantidad
        self.save(update_fields=['cantidad'])
```

```python
# orders/services.py — línea 85 (restauración al cancelar)
@staticmethod
@transaction.atomic
def cancelar_orden(orden):
    for item in orden.items.all():
        stock = StockPorTalla.objects.select_for_update().get(
            producto=item.producto,
            talla=item.talla
        )
        stock.aumentar(item.cantidad)
    orden.cancelar()
```
