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
