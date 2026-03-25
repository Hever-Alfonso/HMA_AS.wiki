# Reglas de Programación

Reglas esenciales que todo integrante del equipo debe seguir al desarrollar en UNLABELED. Si un compañero realiza un push que no cumple alguna de estas reglas, debe ser remitido a esta página y a la [Guía de Estilo de Programación](Guia-de-Estilo-de-Programacion) antes de hacer merge.

---

## Rutas (URLs)

**Regla 1: Toda ruta debe estar asociada a un View con `name=`.** No se permite lógica directa ni funciones anónimas en `urls.py`.
```python
# Correcto — accounts/urls.py
path('registro/', views.RegistroView.as_view(), name='registro'),
path('perfil/',   views.PerfilView.as_view(),   name='perfil'),

# Incorrecto
path('registro/', lambda req: HttpResponse("ok")),
```

**Regla 2: Las rutas de cada app van en su propio `urls.py` y se incluyen en `HMA_AS/urls.py` con `include()`.**
```python
# HMA_AS/urls.py
path('',          include('core.urls')),
path('accounts/', include('accounts.urls')),
path('shop/',     include('products.urls')),
path('cart/',     include('cart.urls')),
path('orders/',   include('orders.urls')),
```

**Regla 3: Toda app que defina rutas debe declarar `app_name`** para usar namespacing (`core:home`, `accounts:login`, `cart:detail`, `orders:checkout`).
```python
# products/urls.py
app_name = 'products'

# orders/urls.py
app_name = 'orders'
```

---

## Modelos

**Regla 1: Todo modelo de dominio hereda `TimestampMixin`** para registrar `created_at` y `updated_at` automáticamente.
```python
# products/models.py
class Categoria(TimestampMixin, models.Model): ...
class Marca(TimestampMixin, models.Model): ...
class Producto(TimestampMixin, SoftDeleteMixin, ActivableMixin, models.Model): ...

# orders/models.py
class Orden(TimestampMixin, models.Model): ...
```

**Regla 2: Los modelos con borrado lógico usan `SoftDeleteMixin`. No se usa `delete()` físico en modelos de negocio.**
```python
# core/models.py
def delete(self, using=None, keep_parents=False):
    self.is_deleted = True
    self.deleted_at = timezone.now()
    self.save(update_fields=['is_deleted', 'deleted_at'])
```

**Regla 3: Los campos con opciones fijas usan `TextChoices` de Django.**
```python
# accounts/models.py
class RolUsuario(models.TextChoices):
    CLIENTE = 'cliente', 'Cliente'
    ADMIN   = 'admin',   'Administrador'

# orders/models.py
class EstadoOrden(models.TextChoices):
    PENDIENTE  = 'pendiente',  'Pendiente'
    PAGADA     = 'pagada',     'Pagada'
    CANCELADA  = 'cancelada',  'Cancelada'
```

**Regla 4: Todo `ForeignKey` define explícitamente `on_delete`.**
```python
# products/models.py
marca    = models.ForeignKey(Marca,     on_delete=models.PROTECT, related_name='productos')
categoria = models.ForeignKey(Categoria, on_delete=models.PROTECT, related_name='productos')

# orders/models.py
usuario  = models.ForeignKey(settings.AUTH_USER_MODEL, on_delete=models.PROTECT, related_name='ordenes')
producto = models.ForeignKey(Producto, on_delete=models.PROTECT)
```

**Regla 5: La lógica de negocio compleja va en `services.py`, no en el modelo ni en la vista.**
```python
# orders/services.py
class OrdenService:
    @staticmethod
    @transaction.atomic
    def crear_desde_carrito(usuario, request, datos_envio): ...

    @staticmethod
    @transaction.atomic
    def cancelar_orden(orden): ...
```

---

## Vistas

**Regla 1: Toda vista debe ser una Class-Based View (CBV).** No se usan vistas de función salvo casos excepcionales documentados.
```python
# core/views.py
class HomeView(TemplateView): ...
class AboutView(TemplateView): ...

# products/views.py
class ProductListView(ListView): ...
class ProductDetailView(DetailView): ...

# cart/views.py
class CartDetailView(TemplateView): ...
class CartAddView(View): ...
class CartUpdateView(View): ...
class CartRemoveView(View): ...
```

**Regla 2: Las vistas que requieren autenticación usan `LoginRequiredMixin`. Las que requieren rol de administrador usan `AdminRequiredMixin` (definido en `core/mixins.py`).**
```python
# orders/views.py
class CheckoutView(LoginRequiredMixin, View): ...
class CancelarOrdenView(LoginRequiredMixin, View): ...
class OrdenDetailView(LoginRequiredMixin, View): ...

# accounts/views.py
class PerfilView(LoginRequiredMixin, TemplateView): ...

# core/mixins.py
class AdminRequiredMixin(LoginRequiredMixin):
    def dispatch(self, request, *args, **kwargs):
        if request.user.rol != 'admin':
            return redirect('core:home')
        ...
```

**Regla 3: Ninguna vista contiene lógica de negocio compleja. Se delega siempre a `services.py`.**
```python
# orders/views.py
orden = OrdenService.crear_desde_carrito(request.user, request, datos_envio)
OrdenService.cancelar_orden(orden)
```

**Regla 4: El atributo `template_name` se declara explícitamente en cada CBV.**
```python
# accounts/views.py
class RegistroView(CreateView):
    template_name = 'usuarios/registro.html'

# cart/views.py
class CartDetailView(TemplateView):
    template_name = 'cart/cart_detail.html'
```

---

## Templates

**Regla 1: Todo template de página debe extender `core/base.html`.**
```html
<!-- accounts/templates/usuarios/login.html, línea 1 -->
{% extends 'core/base.html' %}

<!-- accounts/templates/usuarios/perfil.html, línea 1 -->
{% extends 'core/base.html' %}
```

**Regla 2: Todos los templates deben ser archivos HTML.** No se retorna HTML como string desde las vistas.

**Regla 3: Los templates se organizan en carpetas por app.**
```
accounts/templates/usuarios/login.html
accounts/templates/usuarios/perfil.html
orders/templates/orders/checkout.html
products/templates/products/product_list.html
cart/templates/cart/cart_detail.html
```

**Regla 4: No se incluye lógica de negocio en los templates.** Solo lógica de presentación sobre querysets ya preparados por el View.

---

## Transacciones y Stock

**Regla 1: Toda operación que modifique stock se ejecuta con `@transaction.atomic` y `select_for_update()`** para prevenir overselling.
```python
# orders/services.py — crear_desde_carrito
stock = StockPorTalla.objects.select_for_update().get(
    producto=producto_obj,
    talla=talla
)

# orders/services.py — cancelar_orden
stock = StockPorTalla.objects.select_for_update().get(
    producto=item.producto,
    talla=item.talla
)
```

**Regla 2: La cancelación de una orden restaura el stock en la misma transacción atómica.** No se puede cancelar una orden con estado `enviada` o `entregada`.
```python
# orders/models.py
def cancelar(self):
    if self.estado in [self.EstadoOrden.ENVIADA, self.EstadoOrden.ENTREGADA]:
        raise ValueError("No se puede cancelar una orden ya enviada o entregada")
    self.estado = self.EstadoOrden.CANCELADA
    self.save(update_fields=['estado'])
```

---

## Resumen

| Categoría | Regla clave |
|---|---|
| Rutas | Toda ruta va a un CBV con `name=` y `app_name` por app |
| Modelos | Heredar `TimestampMixin`; borrado lógico con `SoftDeleteMixin`; opciones con `TextChoices`; lógica en `services.py` |
| Vistas | Siempre CBV; `LoginRequiredMixin` o `AdminRequiredMixin` según el caso; delegar lógica al servicio |
| Templates | Siempre `{% extends 'core/base.html' %}`; siempre HTML; organizados por app |
| Stock | Siempre `@transaction.atomic` + `select_for_update()` en creación y cancelación |