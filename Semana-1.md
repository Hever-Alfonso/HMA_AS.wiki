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
