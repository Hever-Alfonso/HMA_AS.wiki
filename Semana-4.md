# Semana 4 — Vistas del catálogo, templates de producto y navegación

**Periodo:** Semana 4 del curso  
**Enfoque:** Implementar las vistas públicas del catálogo (listado y detalle), el sistema de filtros, y las páginas estáticas (home, about).

---

## Objetivos de la semana

- Crear `ProductListView` con filtros avanzados (categoría, precio, talla, búsqueda, ordenamiento).
- Crear `ProductDetailView` con galería de imágenes, selector de tallas y productos relacionados.
- Implementar las vistas y templates de `core` (Home y About).
- Conectar todas las rutas URL de las apps.

---

## Actividades por integrante

### Hever (Arquitecto)

- Configuró el archivo raíz de URLs `HMA_AS/urls.py`:
  ```python
  urlpatterns = [
      path('admin/', admin.site.urls),
      path('i18n/', include('django.conf.urls.i18n')),
      path('', include('core.urls')),
      path('accounts/', include('accounts.urls')),
      path('shop/', include('products.urls')),
      path('cart/', include('cart.urls')),
      path('orders/', include('orders.urls')),
  ]
  ```
  Agregó el servicio de archivos media en modo debug: `static(settings.MEDIA_URL, document_root=settings.MEDIA_ROOT)`.
- Definió las URLs de cada app con sus `app_name` para namespacing:
  - `core`: `app_name = 'core'` — `/` (home), `/about/`
  - `accounts`: `app_name = 'accounts'` — `/accounts/registro/`, `/accounts/login/`, `/accounts/logout/`, `/accounts/perfil/`
  - `products`: `app_name = 'products'` — `/shop/`, `/shop/category/<slug>/`, `/shop/<slug>/`
- Configuró los directorios de archivos estáticos y media en `settings.py`:
  ```python
  STATIC_URL = 'static/'
  STATICFILES_DIRS = [os.path.join(BASE_DIR, 'static')]
  MEDIA_URL = '/media/'
  MEDIA_ROOT = os.path.join(BASE_DIR, 'media')
  ```

### Andrés (Desarrollador — UI/UX)

- Diseñó y maquetó el template `core/templates/core/home.html`:
  - **Sección Hero**: título "UNLABELED" en fuente gigante (clamp 52-108px, weight 900), subtítulo con la filosofía de la marca, botón CTA "Explorar Colección" con efecto hover (inversión fondo/texto).
  - **Sección Destacados**: grid responsivo con los 3 primeros productos activos (`featured_products`). Cada card tiene imagen con efecto zoom on hover (`scale(1.04)`), categoría, nombre truncado y precio.
  - **Banner inferior**: fondo invertido (fg como bg), cita filosófica en cursiva, botón "Nuestra Historia" con borde translúcido.
- Diseñó `core/templates/core/about.html`:
  - Hero con "Minimalismo / sin compromiso" en tipografía mixta (bold + italic ligero).
  - Blockquote con la cita de la filosofía de la marca.
  - Grid de 4 valores: Calidad, Atemporalidad, Sin Logos, Manufactura — cada uno con número de orden (01-04) y descripción corta.
  - CTA final "Explorar Colección".
- Diseñó `products/templates/products/product_list.html` (182 líneas):
  - **Sidebar de filtros** (220px fijo):
    - Lista de categorías como links, categoría activa resaltada con `font-weight:700` y subrayado.
    - Filtro de precio con dos inputs numéricos (min/max).
    - Filtro de talla con radio buttons estilizados como botones (seleccionado: fondo lleno).
    - Botón "Aplicar" y link "Limpiar filtros".
  - **Grid de productos** (`auto-fill, minmax(200px, 1fr)`): cards con imagen, categoría, nombre truncado (38 chars) y precio.
  - **Select de ordenamiento**: Lo Nuevo, Precio: Menor a Mayor, Precio: Mayor a Menor (submit automático con `onchange`).
  - **Paginación**: botones Anterior/Siguiente con número de página actual.
- Diseñó `products/templates/products/product_detail.html` (215 líneas):
  - Layout en 2 columnas (grid 1fr/1fr con gap 64px).
  - **Galería**: imagen principal con zoom on hover, thumbnails clicables con JavaScript `changeMainImage()`.
  - **Info**: marca + categoría, nombre, precio, descripción.
  - **Selector de tallas**: radio buttons estilizados, tallas agotadas con línea diagonal. Al seleccionar, muestra unidades disponibles. Alerta en naranja si stock ≤ 3.
  - **Selector de cantidad**: botones −/+ con input numérico central.
  - **Sección "También te puede gustar"**: grid con hasta 4 productos de la misma categoría.

### Moisés (Desarrollador — Lógica)

- Implementó `ProductListView(ListView)` en `products/views.py`:
  - `paginate_by = 12`, `context_object_name = 'products'`.
  - `get_queryset()` con filtros encadenados:
    - Filtro por categoría usando `category_slug` de la URL.
    - Búsqueda por palabra clave (`Q(nombre__icontains=query) | Q(descripcion__icontains=query)`).
    - Filtro de precio mínimo/máximo (`precio__gte`, `precio__lte`).
    - Filtro de talla con disponibilidad (`stock_por_talla__talla=size, stock_por_talla__cantidad__gt=0` con `.distinct()`).
    - Ordenamiento: `price_asc`, `price_desc`, o por defecto `-id` (más recientes primero).
  - `get_context_data()` inyecta: todas las categorías, tallas disponibles, valores actuales de filtros.
- Implementó `ProductDetailView(DetailView)` en `products/views.py`:
  - Filtra solo productos activos en `get_queryset()`.
  - `get_context_data()` ordena las tallas usando `Case/When` con `TALLA_ORDEN = ['XS', 'S', 'M', 'L', 'XL', 'XXL']` para mostrarlas en orden lógico (no alfabético).
  - Carga hasta 4 productos relacionados de la misma categoría, excluyendo el actual.
- Implementó las vistas de `core/views.py`:
  - `HomeView(TemplateView)`: inyecta `featured_products = Producto.objects.filter(activo=True)[:3]` en el contexto.
  - `AboutView(TemplateView)`: solo renderiza el template.

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| URLs raíz configuradas | `HMA_AS/urls.py` | Completado |
| URLs por app | `core/urls.py`, `accounts/urls.py`, `products/urls.py` | Completado |
| Vista de listado con filtros | `products/views.py` (ProductListView) | Completado |
| Vista de detalle de producto | `products/views.py` (ProductDetailView) | Completado |
| Vistas de Home y About | `core/views.py` | Completado |
| Template de listado | `products/templates/products/product_list.html` | Completado |
| Template de detalle | `products/templates/products/product_detail.html` | Completado |
| Templates de Home y About | `core/templates/core/home.html`, `about.html` | Completado |

---

## Decisiones técnicas

1. **`Case/When` para orden de tallas:** Django no ordena `TextChoices` por su posición, así que se usa una expresión `Case/When` en la anotación `talla_order` para forzar XS < S < M < L < XL < XXL.
2. **`paginate_by = 12`:** divisible por 2, 3 y 4 columnas, se adapta bien a grids responsivos.
3. **Filtros como query params:** permite compartir URLs de búsqueda y mantener el estado de filtros entre páginas.
4. **`on_delete=PROTECT` en las FK de Producto:** impide la eliminación accidental de categorías o marcas que tienen productos asociados.
