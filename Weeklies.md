# Semana 1 — Planificación, definición de arquitectura y configuración inicial

**Periodo:** Semana 1 del curso  
**Enfoque:** Definir alcance del proyecto, elegir tecnologías, crear el repositorio y establecer la estructura base.

---

## Objetivos de la semana

- Definir el tema del proyecto (e-commerce de ropa) y el nombre de la tienda (UNLABELED).
- Seleccionar el stack tecnológico y justificar cada elección.
- Crear el repositorio en GitHub y establecer convenciones de trabajo.
- Configurar el proyecto Django inicial con la estructura de apps.

---

## Actividades por integrante

### Hever (Arquitecto)

- Lideró la sesión de definición de arquitectura donde se decidió usar el patrón **MVT** de Django como base del proyecto.
- Definió la estructura de 5 apps desacopladas:
  - `core` — infraestructura compartida (mixins, managers)
  - `accounts` — autenticación y usuarios
  - `products` — catálogo de productos
  - `cart` — carrito de compras
  - `orders` — órdenes y checkout
- Creó el repositorio en GitHub y configuró el archivo `.gitignore` para excluir `__pycache__/`, `*.pyc`, `media/`, `postgres_data/`, `.env` y archivos de IDE.
- Estableció la convención de commits del equipo:
  - `(feat): descripción` — nueva funcionalidad
  - `(fix): descripción` — corrección de errores
  - `(refactor): descripción` — reorganización de código
  - `(docs): descripción` — documentación
  - `(style): descripción` — cambios de estilo/formato
  - `(test): descripción` — tests
- Inicializó el proyecto Django con `django-admin startproject HMA_AS .` y creó las 5 apps con `python manage.py startapp`.

### Andrés (Desarrollador — UI/UX)

- Investigó referencias de diseño para tiendas de ropa online de enfoque minimalista.
- Propuso el nombre **UNLABELED** junto con la filosofía de la marca: "Prendas que hablan por sí mismas. Manufactura premium sin logos."
- Seleccionó la tipografía **Inter** de Google Fonts (pesos 300, 400, 500, 600, 700, 900) como tipografía principal del proyecto.
- Creó el esquema de colores del tema oscuro con variables CSS:
  - `--bg: #0a0a0a` (fondo principal)
  - `--fg: #e8e6e3` (texto principal)
  - `--border: #1a1a1a` (bordes sutiles)
  - `--fg-muted`, `--fg-faint` (textos secundarios)
- Creó el archivo base `static/css/style.css` con el sistema de diseño, reset CSS y utilidades globales.

### Moisés (Desarrollador — Lógica)

- Investigó las opciones de base de datos y justificó la elección de **PostgreSQL 15** por su soporte robusto de transacciones (necesarias para la validación de stock en el futuro).
- Definió el archivo `requirements.txt` con las dependencias iniciales:
  ```
  Django==5.1.6
  python-dotenv==1.0.1
  psycopg2-binary==2.9.11
  gunicorn==22.0.0
  Pillow==10.2.0
  ```
- Creó el archivo `.env` con las variables de entorno para la conexión a base de datos (`SECRET_KEY`, `DEBUG`, `DB_NAME`, `DB_USER`, `DB_PASSWORD`).
- Configuró `settings.py` para cargar variables de entorno con `python-dotenv` y conectar a PostgreSQL:
  ```python
  from dotenv import load_dotenv
  load_dotenv(os.path.join(BASE_DIR, '.env'))

  DATABASES = {
      'default': {
          'ENGINE': 'django.db.backends.postgresql',
          'NAME': os.environ.get('DB_NAME', 'unlabeled_db'),
          ...
      }
  }
  ```

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Repositorio GitHub configurado | `.gitignore`, `README.md` | Completado |
| Proyecto Django inicializado | `manage.py`, `HMA_AS/settings.py`, `HMA_AS/urls.py` | Completado |
| 5 apps creadas (vacías) | `core/`, `accounts/`, `products/`, `cart/`, `orders/` | Completado |
| Dependencias definidas | `requirements.txt` | Completado |
| Variables de entorno | `.env` | Completado |
| Hoja de estilos base | `static/css/style.css` | Completado |
| Convención de commits definida | Documentada en equipo | Completado |

---

## Decisiones técnicas

1. **Django 5.1.6** sobre FastAPI o Flask: se eligió Django por incluir ORM, sistema de templates, panel de admin y arquitectura MVT integrada, lo cual reduce el tiempo de desarrollo.
2. **PostgreSQL 15** sobre SQLite: necesario para transacciones `SELECT FOR UPDATE`, concurrencia real y tipado fuerte. SQLite no soporta bloqueos a nivel de fila.
3. **Pillow 10.2.0**: requerido para el manejo de `ImageField` en Django y para la generación futura de imágenes placeholder.
4. **python-dotenv**: para separar configuración sensible del código fuente, cumpliendo con el principio ETC (Easy To Change).


# Semana 2 — Docker, base de datos y modelo de usuario personalizado

**Periodo:** Semana 2 del curso  
**Enfoque:** Contenerizar el proyecto con Docker, configurar PostgreSQL y crear el modelo de usuario personalizado.

---

## Objetivos de la semana

- Crear el `Dockerfile` y `docker-compose.yml` para orquestar los servicios.
- Configurar la base de datos PostgreSQL con persistencia local.
- Implementar el modelo de usuario personalizado (`Usuario`) con sistema de roles.
- Crear los formularios y vistas de autenticación.

---

## Actividades por integrante

### Hever (Arquitecto)

- Diseñó y creó el `Dockerfile` basado en `python:3.11-slim`:
  - Instalación de dependencias del sistema (`gcc`, `libpq-dev`, `python3-dev`) necesarias para compilar `psycopg2` y `Pillow`.
  - Variables de entorno `PYTHONDONTWRITEBYTECODE=1` y `PYTHONUNBUFFERED=1` para optimizar el comportamiento del contenedor.
  - Comando de producción: `gunicorn --bind 0.0.0.0:8000 HMA_AS.wsgi:application`.
- Creó el `docker-compose.yml` con dos servicios:
  - **`db`** (`postgres:15`): con healthcheck usando `pg_isready`, volumen bind mount a `./postgres_data/data/` para persistencia portable.
  - **`web`**: build desde Dockerfile, comando de desarrollo con `migrate && runserver`, dependencia condicional (`service_healthy`), restart `on-failure`.
- Configuró las variables de entorno en el servicio `web` para que `settings.py` las lea automáticamente: `DB_HOST=db`, `ALLOWED_HOSTS=*`, `DEBUG=True`.
- Implementó el modelo `Usuario` en `accounts/models.py` extendiendo `AbstractUser`:
  ```python
  class Usuario(AbstractUser):
      telefono = models.CharField(max_length=15, blank=True)
      class RolUsuario(models.TextChoices):
          CLIENTE = 'cliente', 'Cliente'
          ADMIN = 'admin', 'Administrador'
      rol = models.CharField(max_length=20, choices=RolUsuario.choices, default=RolUsuario.CLIENTE)
  ```
- Configuró `AUTH_USER_MODEL = 'accounts.Usuario'` en `settings.py` y generó la migración inicial de `accounts`.

### Andrés (Desarrollador — UI/UX)

- Diseñó y maquetó los templates de autenticación siguiendo el tema oscuro minimalista:
  - `accounts/templates/usuarios/login.html` — formulario centrado verticalmente con toggle de visibilidad de contraseña implementado en JavaScript vanilla.
  - `accounts/templates/usuarios/registro.html` — formulario con ayuda contextual para cada campo (`help_text`) y validación visual de errores.
  - `accounts/templates/usuarios/logout.html` — página de cierre de sesión con icono SVG y dos CTAs (volver a login / volver al inicio).
- Implementó el toggle de contraseña con el atributo `data-toggle-password` y un listener que alterna entre `type="password"` y `type="text"`.
- Creó el template base `core/templates/core/base.html` con:
  - Navbar con enlaces: Inicio, Tienda, Nosotros, Carrito.
  - Bloque de mensajes de Django (`{% if messages %}...`).
  - Footer con nombre de marca, enlaces de navegación y copyright dinámico (`{% now "Y" %}`).
  - Inclusión de React 18 CDN (para uso futuro en el carrito).
  - Carga de `{% load static i18n %}` para archivos estáticos y traducciones.

### Moisés (Desarrollador — Lógica)

- Implementó los formularios de autenticación en `accounts/forms.py`:
  - `CustomUserCreationForm` extiende `UserCreationForm` con campos `username`, `email`, `telefono`. En el método `save()` asigna automáticamente `rol = RolUsuario.CLIENTE`.
  - `CustomUserChangeForm` extiende `UserChangeForm` para el panel de admin.
- Implementó las vistas de autenticación en `accounts/views.py`:
  - `RegistroView(CreateView)` — usa `CustomUserCreationForm`, hace login automático al registrarse y muestra mensaje de éxito.
  - `CustomLoginView(LoginView)` — extiende la vista predeterminada para agregar lógica de sincronización de carrito (implementada en semanas posteriores).
  - `CustomLogoutView(View)` — maneja tanto GET como POST, hace logout y renderiza el template de despedida.
  - `PerfilView(LoginRequiredMixin, TemplateView)` — requiere autenticación, muestra información del usuario.
- Configuró las URL de autenticación en `settings.py`:
  ```python
  LOGIN_URL = 'accounts:login'
  LOGIN_REDIRECT_URL = 'core:home'
  LOGOUT_REDIRECT_URL = 'core:home'
  ```
- Registró el modelo `Usuario` en el admin con `CustomUserAdmin` que extiende `UserAdmin`, añadiendo `telefono` y `rol` a los fieldsets y al listado.

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Contenerización Docker | `Dockerfile`, `docker-compose.yml` | Completado |
| Persistencia de BD portable | `postgres_data/data/` (bind mount) | Completado |
| Modelo de usuario personalizado | `accounts/models.py` | Completado |
| Formularios de usuario | `accounts/forms.py` | Completado |
| Vistas de autenticación | `accounts/views.py` | Completado |
| Templates de autenticación | `usuarios/login.html`, `registro.html`, `logout.html` | Completado |
| Template base del proyecto | `core/templates/core/base.html` | Completado |
| Admin de usuarios | `accounts/admin.py` | Completado |
| Migración inicial de accounts | `accounts/migrations/0001_initial.py` | Completado |

---

## Decisiones técnicas

1. **Bind mount vs named volume:** se optó por bind mount (`./postgres_data/data/`) para que la base de datos sea portable al zipar el proyecto, facilitando la entrega académica.
2. **`AbstractUser` vs `AbstractBaseUser`:** se eligió `AbstractUser` porque hereda campos estándar (`username`, `email`, `password`, etc.) y solo requiere agregar `telefono` y `rol`, manteniendo la compatibilidad con `UserAdmin`.
3. **`TextChoices` para roles:** usar la subclase `RolUsuario(TextChoices)` proporciona validación automática y representación legible en el admin.
4. **React CDN en base.html:** se incluyó React 18 vía CDN desde la semana 2 anticipando su uso en el componente interactivo del carrito (semana 5).



# Semana 3 — Mixins reutilizables, managers personalizados y modelos del catálogo

**Periodo:** Semana 3 del curso  
**Enfoque:** Implementar la capa de infraestructura reutilizable en `core` y desarrollar los modelos completos del catálogo de productos.

---

## Objetivos de la semana

- Crear los mixins abstractos y managers personalizados para aplicar DRY.
- Diseñar e implementar los modelos de `products`: `Categoria`, `Marca`, `Producto`, `ImagenProducto`, `StockPorTalla`.
- Configurar el panel de administración de productos con inlines.
- Crear el management command `populate_db` para generar datos de prueba.

---

## Actividades por integrante

### Hever (Arquitecto)

- Diseñó e implementó los 3 mixins abstractos en `core/models.py`:
  - **`TimestampMixin`**: agrega `created_at` (`auto_now_add`) y `updated_at` (`auto_now`) a cualquier modelo que lo herede.
  - **`SoftDeleteMixin`**: implementa borrado lógico con `is_deleted` (BooleanField) y `deleted_at` (DateTimeField nullable). Sobrescribe `delete()` para marcar como borrado, y provee `hard_delete()` (borrado físico) y `restore()`.
  - **`ActivableMixin`**: campo `activo` (BooleanField, default True) con métodos `activar()` y `desactivar()`.
- Implementó los 2 managers personalizados en `core/managers.py`:
  - **`SoftDeleteManager`**: filtra `is_deleted=False` por defecto en `get_queryset()`. Métodos adicionales: `deleted()` (solo borrados), `with_deleted()` (todos).
  - **`ActiveManager`**: filtra `activo=True` por defecto.
- Creó los mixins de vista en `core/mixins.py`:
  - **`SuccessMessageMixin`**: agrega un `messages.success()` automáticamente en `form_valid()`.
  - **`AdminRequiredMixin(LoginRequiredMixin)`**: verifica que `request.user.rol == 'admin'`, redirige con error si no cumple.
  - **`OwnerRequiredMixin(UserPassesTestMixin)`**: verifica que `obj.usuario == request.user`.
- Diseñó el modelo `Producto` con herencia múltiple de mixins:
  ```python
  class Producto(TimestampMixin, SoftDeleteMixin, ActivableMixin, models.Model):
  ```
  Configuró tres managers distintos para manejar diferentes consultas:
  - `objects = SoftDeleteManager()` — default, excluye borrados
  - `activos = ActiveManager()` — solo activos
  - `all_objects = models.Manager()` — acceso sin filtros (usado en `populate_db`)

### Andrés (Desarrollador — UI/UX)

- Implementó el management command `populate_db` en `products/management/commands/populate_db.py` (296 líneas):
  - Definió 10 categorías de ropa: Camiseta, Pantalón, Suéter, Vestido, Abrigo, Sandalia, Camisa, Zapatilla, Bolso, Bota.
  - Definió 8 marcas ficticias: Opulence, Vanguard, Élan, NovaTrend, Aether, Luxen, Prism, Velour.
  - Creó la función `generar_imagen_placeholder()` usando Pillow para generar imágenes PNG de 400×400 con:
    - Color de fondo basado en la categoría (paleta `COLORES_CATEGORIA`).
    - Degradado sutil de arriba hacia abajo.
    - Rectángulo oscuro inferior con nombre de categoría y producto como texto.
  - Creó `generar_imagen_categoria()` para portadas de categoría (400×300) con color centrado y nombre en grande.
  - Implementó la generación de nombres combinatorios: categoría + adjetivo aleatorio + color + material + marca (ejemplo: "Camiseta Elegante Negro — Algodón | Opulence").
  - Creó 3 templates de descripción que se seleccionan aleatoriamente por producto.
  - El comando acepta argumentos `--productos` (default: 50) y `--limpiar` (elimina datos existentes).
  - Precios entre $29.900 y $499.900 COP (múltiplos de 100).
  - Stock aleatorio por talla (0 a 30 unidades por cada una de las 6 tallas).
- Creó las descripciones de categorías (`DESCRIPCIONES_CATEGORIAS`) para mostrar en la tienda.

### Moisés (Desarrollador — Lógica)

- Implementó los modelos del catálogo en `products/models.py`:
  - **`Categoria(TimestampMixin)`**: `nombre` (unique), `slug` (unique, auto-generado en `save()`), `descripcion`, `imagen_portada` (ImageField).
  - **`Marca(TimestampMixin)`**: `nombre` (unique), `slug` (unique, auto-generado).
  - **`Producto`**: `nombre`, `slug`, `descripcion`, `precio` (DecimalField con `MinValueValidator(0.01)`), ForeignKey a `Marca` y `Categoria` (ambas con `on_delete=PROTECT`), `imagen`.
  - **`ImagenProducto`**: ForeignKey a Producto (CASCADE), `imagen` con upload path dinámico `productos/%Y/%m/%d/`, `orden` (PositiveIntegerField), `es_principal` (BooleanField).
  - **`StockPorTalla`**: ForeignKey a Producto (CASCADE), `talla` con `TextChoices` (XS, S, M, L, XL, XXL), `cantidad` (PositiveIntegerField). Métodos `aumentar()`, `disminuir()` (con validación de insuficiencia) y `esta_disponible()`. Constraint `unique_together = ['producto', 'talla']`.
- Agregó propiedades computadas al modelo `Producto`:
  - `stock_total`: suma de todas las cantidades de `stock_por_talla` usando `aggregate(Sum)`.
  - `tiene_stock`: retorna `True` si `stock_total > 0`.
- Configuró el admin de productos en `products/admin.py`:
  - `StockPorTallaInline` y `ImagenProductoInline` como `TabularInline` dentro del admin de Producto.
  - `ProductoAdmin`: `list_display` con nombre, marca, categoría, precio, activo y `stock_total`. Filtros por marca, categoría y activo. Búsqueda por nombre, descripción y nombres de marca/categoría. `prepopulated_fields` para slug. Exclusión de `is_deleted` y `deleted_at` del formulario.
  - Admins separados para `Categoria`, `Marca` (con `prepopulated_fields`) y `StockPorTalla` (con filtro por talla).

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Mixins abstractos | `core/models.py` (TimestampMixin, SoftDeleteMixin, ActivableMixin) | Completado |
| Managers personalizados | `core/managers.py` (SoftDeleteManager, ActiveManager) | Completado |
| Mixins de vista | `core/mixins.py` (SuccessMessageMixin, AdminRequiredMixin, OwnerRequiredMixin) | Completado |
| Modelos del catálogo | `products/models.py` (5 modelos) | Completado |
| Admin del catálogo | `products/admin.py` (con inlines) | Completado |
| Comando populate_db | `products/management/commands/populate_db.py` | Completado |
| Migraciones de products | `products/migrations/0001_initial.py` | Completado |

---

## Decisiones técnicas

1. **Herencia múltiple de mixins en `Producto`:** se eligió composición de mixins (`TimestampMixin + SoftDeleteMixin + ActivableMixin`) sobre una clase base única para poder aplicar cada comportamiento selectivamente a diferentes modelos.
2. **`on_delete=PROTECT` en ForeignKeys de Producto:** se protegen `Marca` y `Categoria` para evitar la eliminación accidental cuando tienen productos asociados.
3. **Tres managers en `Producto`:** `objects` (sin borrados), `activos` (solo activos), `all_objects` (sin filtros). Esto permite consultas específicas según el contexto sin repetir filtros manualmente.
4. **`unique_together` en `StockPorTalla`:** garantiza a nivel de base de datos que no existan duplicados de la misma talla para un mismo producto.
5. **Generación de imágenes con Pillow:** se descartó depender de un dataset externo (Fashion MNIST) para simplificar la ejecución. Las imágenes se generan programáticamente con degradados y texto.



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


# Semana 7 — Internacionalización, panel de administración y perfil de usuario

**Periodo:** Semana 7 del curso  
**Enfoque:** Implementar soporte multiidioma (español/inglés), pulir el panel de administración y completar la vista de perfil con historial de órdenes.

---

## Objetivos de la semana

- Internacionalizar todos los templates con tags `{% trans %}` y `{% blocktranslate %}`.
- Configurar Django i18n con `LocaleMiddleware`, `LOCALE_PATHS` y catálogos de traducción.
- Añadir selector de idioma en la barra de navegación.
- Pulir la configuración regional (separadores de miles, zona horaria colombiana).
- Completar y mejorar la vista de perfil del usuario.

---

## Actividades por integrante

### Hever (Arquitecto)

- Configuró el sistema de internacionalización en `settings.py`:
  ```python
  LANGUAGE_CODE = 'es'
  LANGUAGES = [
      ('es', 'Español'),
      ('en', 'English'),
  ]
  LOCALE_PATHS = [os.path.join(BASE_DIR, 'locale')]
  USE_I18N = True
  USE_TZ = True
  TIME_ZONE = 'America/Bogota'
  ```
- Agregó `django.middleware.locale.LocaleMiddleware` en `MIDDLEWARE` (entre `SessionMiddleware` y `CommonMiddleware`) para detectar el idioma preferido del usuario.
- Configuró los separadores numéricos para el formato colombiano:
  ```python
  USE_THOUSAND_SEPARATOR = True
  NUMBER_GROUPING = 3
  THOUSAND_SEPARATOR = '.'
  DECIMAL_SEPARATOR = ','
  ```
- Incluyó la ruta de cambio de idioma en `HMA_AS/urls.py`: `path('i18n/', include('django.conf.urls.i18n'))`.
- Revisó todos los admin registros para asegurar que los `verbose_name` y `verbose_name_plural` estuvieran en español:
  - `Categorías`, `Productos`, `Órdenes`, `Items de Orden`, `Carritos`, `Items de Carrito`, `Stock por Tallas`, `Imágenes de Productos`, `Usuarios`.

### Andrés (Desarrollador — UI/UX)

- Marcó todos los textos visibles al usuario con tags de traducción en los 12 templates HTML:
  - `{% trans "texto" %}` para cadenas simples (títulos, botones, labels).
  - `{% blocktranslate %}...{% endblocktranslate %}` para bloques con variables o HTML embebido.
  - Ejemplos de traducciones aplicadas:
    | Template | Cadenas traducidas |
    |---|---|
    | `base.html` | Inicio, Tienda, Nosotros, Carrito, Mi Perfil, SALIR, Todos los derechos reservados |
    | `home.html` | Nueva Colección, Explorar Colección, Selección, Destacados, Ver todo, La filosofía, Nuestra Historia |
    | `product_list.html` | Filtros, Categoría, Todo, Precio, Min, Max, Talla, Aplicar, Limpiar filtros, Colección, Todos los Productos, Lo Nuevo, Precio: Menor a Mayor, Sin resultados, Anterior, Siguiente |
    | `product_detail.html` | Tienda (breadcrumb), Talla, Cantidad, Agregar al Carrito, Selecciona una talla, unidades disponibles, También te puede gustar |
    | `cart_detail.html` | Tu selección, Carrito, Productos, Precio, Subtotal, Resumen, Total, Proceder al Pago, Inicia Sesión para Pagar, Seguir Comprando, Tu carrito está vacío, Explorar Tienda |
    | `checkout.html` | Finalizar compra, Checkout, Datos de envío, Dirección de Envío, Ciudad, Código Postal, Teléfono de Contacto, Confirmar y Pagar Orden, Volver al Carrito |
    | `detalle.html` | Detalle de Orden, Orden, Fecha, Dirección de envío, Costo de envío, Productos, Artículo, Talla, Cant., Subtotal, Total pagado, Cancelar orden, Seguir comprando |
    | `perfil.html` | Cuenta, Mi Perfil, Información Personal, Usuario, Email, Nombre, Teléfono, Miembro desde, Órdenes Recientes, Cerrar Sesión |
    | `login.html` | Iniciar Sesión, Bienvenido de nuevo, Mostrar, ¿No tienes cuenta?, Regístrate |
    | `registro.html` | Crear Cuenta, Únete a la comunidad UNLABELED, Mostrar, ¿Ya tienes cuenta?, Inicia Sesión |
    | `logout.html` | Sesión Terminada, Hasta pronto, Has cerrado tu sesión exitosamente, Iniciar Sesión, Volver al inicio |
    | `about.html` | Nosotros, Nuestra Filosofía, Minimalismo, sin compromiso, Calidad, Atemporalidad, Sin Logos, Manufactura, Explorar Colección |
- Implementó el **selector de idioma** en `base.html` usando `{% get_current_language %}`, `{% get_available_languages %}` y `{% get_language_info_list %}`:
  ```html
  <form action="{% url 'set_language' %}" method="post">
      {% csrf_token %}
      <input name="next" type="hidden" value="{{ request.path }}">
      <select name="language" onchange="this.form.submit()">
          {% for language in languages %}
          <option value="{{ language.code }}" {% if language.code == LANGUAGE_CODE %}selected{% endif %}>
              {{ language.code|upper }}
          </option>
          {% endfor %}
      </select>
  </form>
  ```
  El selector aparece en la navbar, estilizado sin bordes, con la misma tipografía y peso que los enlaces de navegación.

### Moisés (Desarrollador — Lógica)

- Generó los catálogos de traducción ejecutando:
  ```bash
  docker compose exec web python manage.py makemessages -l en
  ```
  Esto creó el archivo `locale/en/LC_MESSAGES/django.po` con todas las cadenas marcadas con `{% trans %}`.
- Tradujo manualmente todas las cadenas al inglés en el archivo `.po`, incluyendo las traducciones contextuales y los plurales.
- Compiló las traducciones:
  ```bash
  docker compose exec web python manage.py compilemessages
  ```
  Generó el archivo binario `locale/en/LC_MESSAGES/django.mo`.
- Completó la vista `PerfilView` en `accounts/views.py` y su template `perfil.html`:
  - Sección "Información Personal" con grid de datos: usuario, email, nombre, teléfono, fecha de registro.
  - Sección "Órdenes Recientes": lista las últimas 5 órdenes del usuario con badges de estado coloridos (usando la misma lógica de colores que `detalle.html`), monto total y flecha de enlace.
  - Botón "Cerrar Sesión" al final de la página con form POST.
- Verificó que la sincronización sesión ↔ BD del carrito funcionara correctamente cuando el usuario cambia de idioma durante la sesión.

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Configuración i18n | `settings.py` (LANGUAGES, LOCALE_PATHS, LocaleMiddleware) | Completado |
| Traducciones en templates | 12 archivos HTML actualizados con `{% trans %}` | Completado |
| Catálogos de traducción | `locale/en/LC_MESSAGES/django.po`, `django.mo` | Completado |
| Selector de idioma | `core/templates/core/base.html` (formulario i18n) | Completado |
| Vista de perfil completa | `accounts/views.py`, `usuarios/perfil.html` | Completado |
| Formato regional colombiano | `settings.py` (separadores de miles, zona horaria) | Completado |

---

## Decisiones técnicas

1. **`LocaleMiddleware` entre Session y Common:** el orden es crítico — debe ir después de `SessionMiddleware` (para acceder a la sesión donde se guarda la preferencia de idioma) y antes de `CommonMiddleware`.
2. **`{% trans %}` vs `{% blocktranslate %}`:** se usa `{% trans %}` para cadenas simples sin variables, y `{% blocktranslate %}` cuando la cadena contiene variables de template o HTML que debe preservarse.
3. **Selector con submit automático (`onchange`):** evita que el usuario tenga que hacer clic en un botón adicional para cambiar de idioma, mejorando la experiencia.
4. **`America/Bogota` como `TIME_ZONE`:** el mercado objetivo es colombiano, así que las fechas se muestran en hora local colombiana (UTC-5).



# Semana 8 — Pulido final, documentación, pruebas y entrega

**Periodo:** Semana 8 del curso  
**Enfoque:** Corregir bugs encontrados en pruebas manuales, documentar el proyecto, refactorizar código y preparar la entrega final.

---

## Objetivos de la semana

- Realizar pruebas manuales del flujo completo: registro → explorar → carrito → checkout → orden → cancelación.
- Corregir bugs y edge cases encontrados durante las pruebas.
- Escribir la documentación completa del proyecto (`README.md`, `COMMANDS.md`).
- Refactorizar código para consistencia y limpieza.
- Preparar el repositorio para entrega académica.

---

## Actividades por integrante

### Hever (Arquitecto)

- Realizó una auditoría de seguridad del proyecto:
  - Verificó que `SECRET_KEY` se carga desde variables de entorno (no hardcodeada en código).
  - Confirmó que `DEBUG` se lee de `.env` y por defecto es `False` en producción.
  - Verificó que `ALLOWED_HOSTS` no incluye `*` en producción (solo en Docker dev).
  - Revisó que todas las operaciones sensibles (login, logout, checkout, cancelar orden) usan `{% csrf_token %}` en los formularios.
  - Confirmó que `CustomLogoutView` maneja tanto GET como POST para prevenir CSRF logout attacks.
  - Validó que `OrdenDetailView` filtra por `usuario=request.user` para que un usuario no pueda ver órdenes de otros.
  - Verificó los 4 password validators configurados en `AUTH_PASSWORD_VALIDATORS`.
- Realizó pruebas del flujo de datos del carrito:
  - Probó agregar productos al carrito sin estar autenticado (sesión).
  - Probó registrarse y verificar que el carrito de sesión se preserva.
  - Probó hacer login y verificar la sincronización sesión ↔ BD.
  - Probó el edge case de agregar el mismo producto en la misma talla dos veces (debe sumar cantidades, no duplicar).
  - Probó que el carrito se marca como `CONVERTIDO` después de un checkout exitoso.
- Escribió el archivo `COMMANDS.md` con la documentación completa de comandos:
  - Conceptos clave (imagen, contenedor, volumen, bind mount).
  - Guía paso a paso para correr el proyecto con Docker.
  - Comandos Django dentro del contenedor (migrate, makemigrations, shell).
  - Comandos útiles de Docker (up -d, logs, down, build --no-cache).
  - Guía de reinicio total (borrar datos, medias, reconstruir).
  - Nota sobre persistencia de `postgres_data/data/`.

### Andrés (Desarrollador — UI/UX)

- Corrigió el bug de la página de logout: el template de logout inicialmente usaba la página de admin por defecto de Django. Se creó `usuarios/logout.html` con diseño consistente (tema oscuro, ícono SVG, botones de vuelta).
- Mejoró la accesibilidad de los formularios de autenticación:
  - Agregó `title` descriptivos en los inputs de checkout para mejorar la validación nativa del navegador.
  - Verificó que los `for`/`id` de labels e inputs coinciden en todos los formularios.
  - Agregó `oninvalid` y `oninput` personalizados en el checkout para mensajes en español.
- Pulió detalles de UI:
  - Ajustó el truncado de nombres de producto: 42 chars en home, 38 en listado, 30 en breadcrumb de detalle.
  - Verificó que las imágenes sin producto mostraran el SVG placeholder correctamente.
  - Ajustó el estilo del selector de idioma para que no tenga bordes visibles y se integre visualmente con la navbar.
  - Verificó la responsividad del grid de productos y la sidebar de filtros.
- Escribió el `README.md` principal del proyecto (190 líneas):
  - Tabla de integrantes y roles.
  - Descripción del proyecto con alcance, actores y tecnologías.
  - Explicación de la arquitectura MVT con detalle de cada app.
  - Árbol de estructura del proyecto.
  - Tabla de rutas principales con descripción y nivel de acceso.
  - Guía de ejecución con 4 pasos (levantar, poblar, superusuario, abrir).
  - Sección de persistencia de datos y principios aplicados.

### Moisés (Desarrollador — Lógica)

- Probó el flujo completo de órdenes:
  - Verificó que `crear_desde_carrito()` descuenta correctamente el stock por talla.
  - Probó el edge case de overselling: abrir dos pestañas, agregar el último item disponible en ambos carritos, hacer checkout en ambas. Verificó que la segunda falla con "Stock insuficiente" gracias a `select_for_update()`.
  - Probó que `cancelar_orden()` restaura el stock atómicamente.
  - Verificó que no se puede cancelar una orden ya cancelada (retorna temprano).
  - Verificó que no se puede cancelar una orden `enviada` o `entregada` (lanza `ValueError`).
- Corrigió un bug en `CartUpdateView`: cuando la cantidad enviada es 0 o negativa, ahora se remueve el item en lugar de dejarlo con cantidad inválida:
  ```python
  if cantidad <= 0:
      cart.remove(producto=producto, talla=talla)
      return redirect("cart:detail")
  ```
- Corrigió un bug en `Cart.add()`: si la cantidad resultante queda ≤ 0 después de la operación, se elimina el item del diccionario:
  ```python
  if self.cart[key]["cantidad"] <= 0:
      del self.cart[key]
  ```
- Verificó la consistencia de mensajes de usuario en español:
  - "Debes seleccionar una talla." (agregar sin talla)
  - "La talla {talla} está agotada." (agregar talla sin stock)
  - "No hay suficiente stock para la talla {talla}." (actualizar excediendo stock)
  - "Producto agregado al carrito." (éxito)
  - "¡Gracias por tu compra! Tu orden #{id} ha sido confirmada." (checkout exitoso)
  - "La orden #{id} ha sido cancelada y el stock restaurado." (cancelación exitosa)
  - "El carrito está vacío." (checkout con carrito vacío)
  - "Stock insuficiente para {nombre} talla {talla}. (Quedan {n})" (stock insuficiente)
- Realizó una limpieza general del código:
  - Verificó que todos los imports estén ordenados: stdlib → Django → third-party → local.
  - Eliminó imports no utilizados.
  - Verificó la consistencia del naming: modelos en español (`Producto`, `Carrito`, `Orden`), campos en español (`nombre`, `precio`, `cantidad`), constantes en inglés (`SESSION_KEY`, `TALLA_ORDEN`).

---

## Entregables de la semana

| Entregable | Archivo(s) | Estado |
|---|---|---|
| Pruebas manuales del flujo completo | Registro → Catálogo → Carrito → Checkout → Orden → Cancelación | Completado |
| Corrección de bugs (logout, carrito, stock) | `accounts/views.py`, `cart/cart.py`, `cart/views.py` | Completado |
| Documentación README | `README.md` (190 líneas) | Completado |
| Documentación de comandos | `COMMANDS.md` (141 líneas) | Completado |
| Auditoría de seguridad | Revisión de CSRF, auth, permisos | Completado |
| Limpieza de código | Imports, naming, consistencia | Completado |
| Repositorio preparado para entrega | `.gitignore` actualizado, archivos temporales removidos | Completado |

---

## Resumen de pruebas realizadas

| Flujo probado | Resultado | Notas |
|---|---|---|
| Registro de usuario nuevo | OK | Auto-login, rol=cliente, mensaje de bienvenida |
| Login con carrito existente en sesión | OK | Sincronización sesión → BD → sesión |
| Explorar catálogo con filtros | OK | Categoría, precio, talla, búsqueda, ordenamiento |
| Agregar producto al carrito | OK | Validación de talla y stock |
| Modificar cantidad en carrito (React) | OK | Submit programático, validación de stock |
| Checkout con formulario válido | OK | Crea orden, descuenta stock, limpia carrito |
| Checkout con carrito vacío | OK | Redirige con error "El carrito está vacío" |
| Checkout con stock insuficiente | OK | Rollback atómico, mensaje de error específico |
| Cancelar orden pendiente/pagada | OK | Restaura stock, cambia estado a cancelada |
| Cancelar orden ya enviada | OK | Error "No se puede cancelar una orden ya enviada o entregada" |
| Ver perfil con órdenes | OK | Lista últimas 5 órdenes con badge de estado |
| Cambio de idioma (ES ↔ EN) | OK | Persiste en sesión, no pierde carrito |
| Admin: crear/editar productos | OK | Inlines de stock y galería funcionan |
| Comando populate_db | OK | Crea 50 productos en 10 categorías con imágenes |

---

## Decisiones técnicas finales

1. **`CustomLogoutView` con GET y POST:** se implementó soporte para ambos métodos HTTP porque algunos navegadores envían GET al cerrar sesión desde links, pero la práctica segura es usar POST con CSRF token.
2. **Documentación en español:** dado que el mercado objetivo y el equipo son hispanohablantes, toda la documentación (README, COMMANDS, wiki, mensajes al usuario) se mantiene en español.
3. **Persistencia portable con `postgres_data/data/`:** al incluir la carpeta de datos de PostgreSQL en el zip del proyecto, el equipo puede compartir el proyecto con datos precargados sin necesidad de ejecutar `populate_db` nuevamente.
4. **No se implementaron tests automatizados:** por restricciones de tiempo académico, las pruebas fueron manuales. Los archivos `tests.py` de cada app quedan como placeholder para implementación futura.
