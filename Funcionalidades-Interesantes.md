# Funcionalidades Interesantes

Esta página describe las 4 funcionalidades más destacadas del proyecto UNLABELED desde la perspectiva del usuario, indicando en qué archivos están implementadas y desde qué línea exacta arranca cada una.

---

## 1. Búsqueda y filtrado de productos

**Descripción**
El usuario puede buscar productos por nombre o descripción usando una barra de búsqueda, y además filtrar los resultados por categoría, rango de precio y talla disponible. También puede ordenar los resultados por precio ascendente o descendente. Todos los filtros son combinables entre sí y se aplican al enviar el formulario.

**Archivo:** `products/views.py`
**Línea de inicio:** línea 12

```python
# products/views.py — línea 12
def get_queryset(self):
    queryset = Producto.objects.filter(activo=True)

    # Búsqueda por nombre o descripción
    query = self.request.GET.get('q')
    if query:
        queryset = queryset.filter(           # línea 24
            Q(nombre__icontains=query) |
            Q(descripcion__icontains=query)
        )

    # Filtro por precio
    min_price = self.request.GET.get('min_price')
    max_price = self.request.GET.get('max_price')
    if min_price:
        queryset = queryset.filter(precio__gte=min_price)   # línea 33
    if max_price:
        queryset = queryset.filter(precio__lte=max_price)   # línea 35

    # Filtro por talla con stock disponible
    size_name = self.request.GET.get('size')
    if size_name:
        queryset = queryset.filter(           # línea 40
            stock_por_talla__talla=size_name,
            stock_por_talla__cantidad__gt=0
        ).distinct()

    # Ordenamiento
    sort = self.request.GET.get('sort')
    if sort == 'price_asc':
        queryset = queryset.order_by('precio')        # línea 48
    elif sort == 'price_desc':
        queryset = queryset.order_by('-precio')       # línea 50
```

---

## 2. Traducción de la interfaz en español e inglés

**Descripción**
El usuario puede cambiar el idioma de toda la interfaz entre español e inglés usando un selector desplegable en la barra de navegación. El cambio aplica inmediatamente a todos los textos de la aplicación — menús, botones, etiquetas y mensajes. La configuración del idioma se mantiene durante la sesión.

**Archivos y líneas de inicio:**

- Configuración de idiomas → `HMA_AS/settings.py` — línea 124
- URL del selector de idioma → `HMA_AS/urls.py` — línea 24
- Selector visible en el navbar → `core/templates/core/base.html` — línea 30

```python
# HMA_AS/settings.py — línea 124
LANGUAGE_CODE = 'es'

LANGUAGES = [
    ('es', 'Español'),
    ('en', 'English'),
]

LOCALE_PATHS = [ BASE_DIR / 'locale' ]

USE_I18N = True
```

```python
# HMA_AS/urls.py — línea 24
path('i18n/', include('django.conf.urls.i18n')),
```

```html
<!-- core/templates/core/base.html — línea 30 -->
<form action="{% url 'set_language' %}" method="post">
    {% csrf_token %}
    <select name="language" onchange="this.form.submit()">
        {% get_current_language as LANGUAGE_CODE %}
        {% get_available_languages as LANGUAGES %}
        {% get_language_info_list for LANGUAGES as languages %}
        {% for language in languages %}
            <option value="{{ language.code }}"
                {% if language.code == LANGUAGE_CODE %}selected{% endif %}>
                {{ language.code|upper }}
            </option>
        {% endfor %}
    </select>
</form>
```

---

## 3. Carrito sin necesidad de cuenta

**Descripción**
El usuario puede agregar productos al carrito y navegar por la tienda sin estar registrado ni haber iniciado sesión. El carrito se mantiene activo durante toda la sesión anónima. Cuando el usuario decide hacer login para finalizar la compra, los items que tenía en el carrito como anónimo se conservan automáticamente y se sincronizan con su cuenta.

**Archivos y líneas de inicio:**

- Carrito de sesión (anónimo) → `cart/cart.py` — línea 5
- Sincronización anónimo → cuenta al hacer login → `accounts/views.py` — línea 23

```python
# cart/cart.py — línea 5
class Cart:
    SESSION_KEY = "cart"

    def __init__(self, request):
        self.session = request.session
        cart = self.session.get(self.SESSION_KEY)
        if not cart:
            cart = self.session[self.SESSION_KEY] = {}   # línea 13
        self.cart = cart
```

```python
# accounts/views.py — línea 23
class CustomLoginView(LoginView):
    def form_valid(self, form):
        session_cart = Cart(self.request)

        # Si venía comprando como anónimo, se preservan los items al hacer login
        if len(session_cart) > 0:
            db_cart, _ = Carrito.objects.get_or_create(
                usuario=user,
                defaults={'estado': Carrito.EstadoCarrito.ACTIVO}
            )
            for s_item in session_cart:
                db_cart.agregar_item(s_item['producto'], s_item['talla'], s_item['cantidad'])
```

---

## 4. Checkout con validación de stock en tiempo real

**Descripción**
Al confirmar una orden, el sistema valida en tiempo real que haya stock suficiente para cada producto y talla seleccionada. Si algún item no tiene las unidades disponibles, el usuario recibe un mensaje de error claro indicando qué producto se quedó sin stock y cuántas unidades quedan. Si todos los items tienen stock, la orden se confirma, el stock se descuenta y el carrito se vacía automáticamente.

**Archivo:** `orders/services.py`
**Línea de inicio:** línea 18

```python
# orders/services.py — línea 18
@staticmethod
@transaction.atomic
def crear_desde_carrito(usuario, request, datos_envio):

    for cart_item in session_cart:                          # línea 43
        stock = StockPorTalla.objects.select_for_update().get(
            producto=producto_obj,
            talla=talla
        )

        # Validación de stock — el usuario recibe este error si no hay suficiente
        if not stock.esta_disponible(cantidad_req):         # línea 53
            raise ValueError(
                f"Stock insuficiente para {producto_obj.nombre} "
                f"talla {talla}. (Quedan {stock.cantidad})"
            )

        stock.disminuir(cantidad_req)                       # línea 59

    orden.calcular_total()
    orden.marcar_como_pagada()
    session_cart.clear()                                    # línea 74
```