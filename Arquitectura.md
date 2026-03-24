# Arquitectura del Proyecto

## Patrón MVT (Modelo - Vista - Template)

El proyecto sigue el patrón arquitectónico **Modelo - Vista - Template** de Django:

- **Modelo**: Define la estructura de datos y la lógica de negocio. Cada app contiene su propio `models.py`. Los modelos abstractos (`TimestampMixin`, `SoftDeleteMixin`, `ActivableMixin`) se centralizan en la app `core` para promover la reutilización (DRY).
- **Vista**: Procesa las solicitudes HTTP y retorna respuestas. Se utilizan predominantemente **Class-Based Views (CBV)**: `TemplateView`, `ListView`, `DetailView`, `CreateView` y `View`. Se protegen rutas con `LoginRequiredMixin`.
- **Template**: Renderiza el HTML. Todos los templates extienden `core/base.html`. Se organizan por app dentro de carpetas `templates/` siguiendo las convenciones de Django.

---

## Estructura de las 5 Apps

### 1. `core` — Base reutilizable

Proporciona la infraestructura compartida por todas las demás apps:

| Archivo | Contenido |
|---|---|
| `models.py` | 3 mixins abstractos: `TimestampMixin`, `SoftDeleteMixin`, `ActivableMixin` |
| `managers.py` | 2 managers personalizados: `SoftDeleteManager`, `ActiveManager` |
| `mixins.py` | 3 mixins de vista: `SuccessMessageMixin`, `AdminRequiredMixin`, `OwnerRequiredMixin` |
| `views.py` | `HomeView` (muestra 3 productos destacados), `AboutView` |
| `urls.py` | Rutas: `/` (home), `/about/` |
| `templates/core/` | `base.html` (layout global con nav, footer, mensajes), `home.html`, `about.html` |

### 2. `accounts` — Autenticación y usuarios

Gestiona el modelo de usuario personalizado y el flujo de autenticación:

| Archivo | Contenido |
|---|---|
| `models.py` | `Usuario` extiende `AbstractUser` con `telefono` y `rol` (cliente/admin) vía `TextChoices` |
| `forms.py` | `CustomUserCreationForm`, `CustomUserChangeForm` |
| `views.py` | `RegistroView`, `CustomLoginView` (sincroniza carrito sesión↔BD), `CustomLogoutView`, `PerfilView` |
| `admin.py` | `CustomUserAdmin` con fieldsets extendidos para `telefono` y `rol` |
| `urls.py` | Rutas: `/accounts/registro/`, `/accounts/login/`, `/accounts/logout/`, `/accounts/perfil/` |
| `templates/usuarios/` | `registro.html`, `login.html`, `logout.html`, `perfil.html` |

### 3. `products` — Catálogo de productos

Contiene toda la lógica del catálogo de productos:

| Archivo | Contenido |
|---|---|
| `models.py` | `Categoria`, `Marca`, `Producto` (con `SoftDeleteMixin` + `ActivableMixin`), `ImagenProducto`, `StockPorTalla` |
| `views.py` | `ProductListView` (filtros: categoría, precio, talla, búsqueda, ordenamiento; paginación 12), `ProductDetailView` (galería, stock, productos relacionados) |
| `admin.py` | `ProductoAdmin` con inlines de `StockPorTalla` e `ImagenProducto`; admins para `Categoria`, `Marca`, `StockPorTalla` |
| `urls.py` | Rutas: `/shop/`, `/shop/category/<slug>/`, `/shop/<slug>/` |
| `management/commands/populate_db.py` | Comando `populate_db` que crea 10 categorías, 8 marcas y 50 productos con imágenes generadas por Pillow |
| `templates/products/` | `product_list.html` (sidebar de filtros + grid), `product_detail.html` (galería + selector talla/cantidad) |

### 4. `cart` — Carrito de compras

Implementa un sistema de carrito dual (sesión + base de datos):

| Archivo | Contenido |
|---|---|
| `cart.py` | Clase `Cart` basada en sesión: `add()`, `remove()`, `update()`, `clear()`, `__iter__()`, `__len__()`, `total` |
| `models.py` | `Carrito` (OneToOne con Usuario, estados: activo/convertido/abandonado), `ItemCarrito` |
| `views.py` | `CartDetailView`, `CartAddView` (validación de stock), `CartUpdateView`, `CartRemoveView` |
| `urls.py` | Rutas: `/cart/`, `/cart/add/`, `/cart/update/`, `/cart/remove/` |
| `templates/cart/` | `cart_detail.html` (tabla de items con componente React para cantidad, resumen con total) |

### 5. `orders` — Órdenes y checkout

Gestiona el proceso de compra y las órdenes:

| Archivo | Contenido |
|---|---|
| `models.py` | `Orden` (6 estados: pendiente→confirmada→pagada→enviada→entregada, cancelada), `ItemOrden` |
| `services.py` | `OrdenService` con `crear_desde_carrito()` (transacción atómica + `select_for_update`) y `cancelar_orden()` |
| `forms.py` | `CheckoutForm` con validadores regex (`solo_numeros_validator`, `solo_texto_ciudad_validator`) |
| `views.py` | `CheckoutView`, `OrdenDetailView`, `CancelarOrdenView` — todas con `LoginRequiredMixin` |
| `admin.py` | `OrdenAdmin` con inline de `ItemOrden`, campos de solo lectura para montos y fechas |
| `urls.py` | Rutas: `/orders/checkout/`, `/orders/<id>/`, `/orders/<id>/cancelar/` |
| `templates/orders/` | `checkout.html` (formulario de envío), `detalle.html` (resumen de orden con badge de estado) |

---

## Comunicación entre Apps

```
core ← base para todas (mixins, managers, templates base)
  ↑
accounts ← autenticación; referenciado por cart y orders (AUTH_USER_MODEL)
  ↑
products ← catálogo; referenciado por cart y orders (Producto, StockPorTalla)
  ↑          ↑
cart ─────┘  │   ← carrito sesión + BD; sincronización en login
  ↑          │
orders ──────┘   ← crea órdenes desde el carrito; descuenta stock atómicamente
```

**Dependencias clave:**
- `accounts.Usuario` es configurado como `AUTH_USER_MODEL` en `settings.py`
- `products.Producto` es referenciado por `cart.ItemCarrito` y `orders.ItemOrden` vía ForeignKey
- `cart.Cart` (sesión) se sincroniza con `cart.Carrito` (BD) en `CustomLoginView`
- `orders.OrdenService` consume tanto `cart.Cart` como `cart.Carrito` y manipula `products.StockPorTalla`

---

## Diagrama de Contenedores Docker

```mermaid
graph LR
    subgraph Docker Compose
        subgraph "web (unlabeled_web)"
            A[Python 3.11-slim<br/>Django 5.1.6<br/>Gunicorn 22.0.0]
        end
        subgraph "db (unlabeled_db)"
            B[PostgreSQL 15]
        end
    end

    C[Navegador del Usuario] -->|HTTP :8000| A
    A -->|psycopg2 :5432| B
    A -->|Bind mount .:/app| D[Código fuente local]
    B -->|Bind mount| E[postgres_data/data/]
```

**Servicio `db`:**
- Imagen: `postgres:15`
- Contenedor: `unlabeled_db`
- Puerto: `5432:5432`
- Volumen: `./postgres_data/data:/var/lib/postgresql/data` (persistencia local)
- Healthcheck: `pg_isready -U postgres` cada 5s

**Servicio `web`:**
- Build: `Dockerfile` en raíz del proyecto
- Contenedor: `unlabeled_web`
- Comando: `bash -c "python manage.py migrate && python manage.py runserver 0.0.0.0:8000"`
- Puerto: `8000:8000`
- Volumen: `.:/app` (bind mount para hot-reload)
- Variables: `DB_NAME`, `DB_USER`, `DB_PASSWORD`, `DB_HOST=db`, `DB_PORT=5432`, `ALLOWED_HOSTS=*`, `DEBUG=True`
- Dependencia: espera a que `db` pase el healthcheck

---

## Principios de Diseño Aplicados

| Principio | Implementación |
|---|---|
| **DRY** | Mixins en `core/models.py` reutilizados en `Producto`, `Carrito`, `Orden`; managers compartidos |
| **ETC** | Modelos desacoplados entre apps; configuración sensible vía variables de entorno (`.env`) |
| **SRP** | `OrdenService` separa la lógica de negocio (creación/cancelación de órdenes) de las vistas |
| **SoftDelete** | `SoftDeleteMixin` + `SoftDeleteManager` impiden el borrado físico de productos |
| **Transacciones atómicas** | `@transaction.atomic` + `select_for_update()` previenen overselling de stock |
