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
