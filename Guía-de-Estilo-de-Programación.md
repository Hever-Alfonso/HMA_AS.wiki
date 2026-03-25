Este proyecto sigue **PEP 8** como guía base de estilo. PEP 8 es el estándar oficial de escritura de código Python, definido por los creadores del lenguaje. A continuación se explica qué establece y cómo se aplica concretamente en UNLABELED.

---

## Qué es PEP 8 y cómo lo usamos

PEP 8 define reglas sobre cómo escribir código Python de forma legible y consistente. Las más relevantes para este proyecto son:

| Regla PEP 8 | Cómo la aplicamos |
|---|---|
| Indentación de 4 espacios | En todos los archivos `.py` del proyecto |
| Máximo 79 caracteres por línea | En modelos, vistas, servicios y forms |
| Clases en `PascalCase` | `Producto`, `OrdenService`, `CartDetailView` |
| Funciones y variables en `snake_case` | `get_context_data`, `precio_unitario`, `esta_disponible` |
| Constantes en `UPPER_SNAKE_CASE` | `SESSION_KEY`, `TALLA_ORDEN` |
| Dos líneas en blanco entre clases | Entre cada clase en `models.py`, `views.py`, etc. |
| Una línea en blanco entre métodos | Entre métodos dentro de un mismo modelo o vista |
| Imports ordenados por origen | Primero estándar, luego Django, luego interno |

Si un compañero hace un push que no sigue estas convenciones, se le remite a esta página antes de hacer merge.

---

## Nomenclatura

### Clases
Se usa `PascalCase` para toda clase, tanto modelos como vistas, servicios y forms.
```python
# products/models.py
class Producto(TimestampMixin, SoftDeleteMixin, ActivableMixin, models.Model): ...
class StockPorTalla(models.Model): ...
class ImagenProducto(models.Model): ...

# orders/services.py
class OrdenService: ...
class MockShippingCalculator: ...

# accounts/forms.py
class CustomUserCreationForm(UserCreationForm): ...
```

### Variables, funciones y métodos
Se usa `snake_case` en todo momento.
```python
# cart/cart.py
def _make_key(self, producto_id, talla): ...
def add(self, producto, talla, cantidad=1, override_cantidad=False): ...

# products/models.py
def esta_disponible(self, cantidad=1): ...
def aumentar(self, cantidad): ...
def disminuir(self, cantidad): ...
```

### Constantes
Se usa `UPPER_SNAKE_CASE`.
```python
# cart/cart.py
SESSION_KEY = "cart"

# products/views.py
TALLA_ORDEN = ['XS', 'S', 'M', 'L', 'XL', 'XXL']
```

---

## Orden de Imports

Se sigue el orden estándar de PEP 8 en todos los archivos del proyecto:
```python
# 1. Librería estándar de Python
from decimal import Decimal

# 2. Librerías de terceros (Django)
from django.db import models, transaction
from django.contrib.auth.mixins import LoginRequiredMixin

# 3. Imports internos del proyecto
from core.models import TimestampMixin, SoftDeleteMixin, ActivableMixin
from core.managers import SoftDeleteManager, ActiveManager
from products.models import Producto, StockPorTalla
```

---

## Modelos

Los modelos usan `TextChoices` para campos con opciones fijas, siempre definidos como clase interna del modelo al que pertenecen.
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

# cart/models.py
class EstadoCarrito(models.TextChoices):
    ACTIVO     = 'activo',     'Activo'
    CONVERTIDO = 'convertido', 'Convertido a Orden'
    ABANDONADO = 'abandonado', 'Abandonado'

# products/models.py
class Talla(models.TextChoices):
    XS  = 'XS',  'Extra Small'
    S   = 'S',   'Small'
    M   = 'M',   'Medium'
    L   = 'L',   'Large'
    XL  = 'XL',  'Extra Large'
    XXL = 'XXL', 'Double Extra Large'
```

Los modelos definen `__str__`, `Meta` y sus métodos en ese orden dentro de la clase.
```python
# cart/models.py
class Carrito(TimestampMixin, models.Model):
    ...
    def __str__(self): ...

    class Meta:
        verbose_name_plural = 'Carritos'

    @property
    def total(self): ...

    def agregar_item(self, producto_obj, talla, cantidad=1): ...
    def limpiar(self): ...
```

Los managers personalizados se declaran explícitamente en el modelo.
```python
# products/models.py
class Producto(...):
    objects     = SoftDeleteManager()
    activos     = ActiveManager()
    all_objects = models.Manager()
```

---

## Vistas

Las vistas declaran `template_name` explícitamente y extraen la lógica de presentación en `get_context_data`. La lógica de negocio va siempre en `services.py`.
```python
# cart/views.py
class CartDetailView(TemplateView):
    template_name = "cart/cart_detail.html"

    def get_context_data(self, **kwargs):
        context = super().get_context_data(**kwargs)
        context["cart_items"] = list(cart)
        context["cart_total"] = cart.total
        return context
```

---

## Forms

Los validadores reutilizables se definen como variables a nivel de módulo, antes de la clase del form.
```python
# orders/forms.py
solo_numeros_validator = RegexValidator(
    regex=r"^\d+$",
    message="Este campo solo permite numeros.",
)

solo_texto_ciudad_validator = RegexValidator(
    regex=r"^[A-Za-zÁÉÍÓÚÜÑáéíóúüñ\s'-]+$",
    message="La ciudad solo puede contener letras y espacios.",
)

class CheckoutForm(forms.Form):
    ciudad            = forms.CharField(validators=[solo_texto_ciudad_validator])
    codigo_postal     = forms.CharField(validators=[solo_numeros_validator])
    telefono_contacto = forms.CharField(validators=[solo_numeros_validator])
```

---

## Propiedades vs Métodos

Se usa `@property` para valores calculados que no modifican estado, y métodos normales para operaciones que sí lo hacen.
```python
# products/models.py — solo lectura, van como @property
@property
def stock_total(self): ...

@property
def tiene_stock(self): ...

# products/models.py — modifican estado, van como métodos normales
def aumentar(self, cantidad): ...
def disminuir(self, cantidad): ...
```

---

## Cómo Aplicar Esta Guía

1. Antes de hacer un commit, verificar que el código sigue las convenciones de nomenclatura y orden de imports descritas arriba.
2. Si un compañero hace un push que no sigue estas convenciones, remitirlo a esta página antes de hacer merge.