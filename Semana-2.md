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
