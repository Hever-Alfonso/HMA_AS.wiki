
# HMA_AS — Tienda de Ropa en Línea UNLABELED

**Proyecto desarrollado como Entregable de Arquitectura de Software 2026-1 — Universidad EAFIT**

HMA_AS es un e-commerce de ropa construido con Django, PostgreSQL y Docker, aplicando la arquitectura MVT (Modelo - Vista - Template) y principios de diseño como DRY y ETC. La tienda se llama **UNLABELED** y está orientada al mercado colombiano.

---

## Tecnologías Utilizadas

| Tecnología | Versión | Uso |
|---|---|---|
| Python | 3.11 | Lenguaje principal |
| Django | 5.1.6 | Framework web (MVT) |
| PostgreSQL | 15 | Base de datos relacional |
| Docker / Docker Compose | — | Contenerización y orquestación |
| Pillow | 10.2.0 | Generación y manejo de imágenes |
| Gunicorn | 22.0.0 | Servidor WSGI para producción |
| React 18 (CDN) | 18 | Componente de cantidad en carrito |
| python-dotenv | 1.0.1 | Variables de entorno |
| psycopg2-binary | 2.9.11 | Driver PostgreSQL |
| Fashion MNIST | — | Inspiración para categorías de datos de prueba |

---

## Equipo

| Nombre | Rol | Áreas de responsabilidad |
|---|---|---|
| Hever Andre Alfonso Jimenez | Arquitecto | Seguridad, base de datos, arquitectura |
| Andrés Felipe Garnica Roa | Desarrollador | UI/UX, traducciones, datos de prueba |
| Moises Arturo Vergara Garces | Desarrollador | Lógica de compras, componentes, estado |

---

## Tabla de Contenido

| Página | Descripción |
|---|---|
| [Arquitectura](https://github.com/Hever-Alfonso/HMA_AS/wiki/Arquitectura) | Patrón MVT, estructura de apps, diagrama de contenedores Docker |
| [Diagrama de Clases](Diagrama-de-Clases.md) | Diagrama UML en Mermaid con todos los modelos, campos, métodos y relaciones |
| [Funcionalidades](Funcionalidades.md) | Lista completa de funcionalidades del cliente y del administrador |
| [Guía de Estilo](Guia-de-Estilo.md) | Convenciones de código, naming, imports, commits |
| [Ejecución](Ejecucion.md) | Guía paso a paso para correr el proyecto con Docker |
| [Semana 1](Semana-1.md) | Planificación inicial y definición de arquitectura |
| [Semana 2](Semana-2.md) | Configuración de Docker, BD y modelo de usuario |
| [Semana 3](Semana-3.md) | Mixins, managers y modelos del catálogo |
| [Semana 4](Semana-4.md) | Vistas del catálogo y templates base |
| [Semana 5](Semana-5.md) | Carrito de compras (sesión + BD) |
| [Semana 6](Semana-6.md) | Órdenes, checkout y servicio transaccional |
| [Semana 7](Semana-7.md) | Internacionalización y panel de administración |
| [Semana 8](Semana-8.md) | Pulido final, documentación y entrega |

---

## Estructura del Proyecto

```
HMA_AS-main/
├── HMA_AS/                   # Configuración principal del proyecto Django
│   ├── settings.py           # Configuración de BD, apps, i18n, archivos estáticos
│   ├── urls.py               # URL raíz: incluye las 5 apps + admin + i18n
│   ├── wsgi.py               # Punto de entrada WSGI (Gunicorn)
│   └── asgi.py               # Punto de entrada ASGI
├── accounts/                 # App de usuarios y autenticación
├── core/                     # Mixins abstractos, managers reutilizables, vistas base
├── products/                 # Catálogo: Producto, Categoría, Marca, Stock, Imágenes
│   └── management/commands/
│       └── populate_db.py    # Comando para poblar BD con datos de prueba (Pillow)
├── cart/                     # Carrito: sesión (Cart) + BD (Carrito, ItemCarrito)
├── orders/                   # Órdenes: Orden, ItemOrden, OrdenService, CheckoutForm
├── static/css/               # Hoja de estilos principal (style.css)
├── locale/                   # Traducciones (es/en)
├── templates/                # Templates base del proyecto
├── Dockerfile                # Imagen Python 3.11-slim con dependencias del sistema
├── docker-compose.yml        # Servicios: db (PostgreSQL 15) + web (Django)
├── requirements.txt          # Dependencias Python
├── COMMANDS.md               # Referencia de comandos Docker y Django
└── README.md                 # Descripción general del proyecto
```

---

## Alcance del Proyecto

**Actores:**
- **Cliente**: navega el catálogo, filtra productos, gestiona carrito, realiza órdenes, ve su perfil e historial de compras
- **Administrador**: gestiona productos, categorías, marcas, stock por talla, órdenes y usuarios desde el panel de Django Admin

**Funcionalidades principales:**
- Catálogo de productos con categorías, marcas y stock por talla
- Filtros avanzados (categoría, precio, talla, ordenamiento)
- Carrito de compras dual (sesión + base de datos) con sincronización al login
- Sistema de órdenes con validación atómica de stock (`select_for_update`)
- Cancelación de órdenes con restauración automática de stock
- Autenticación con roles (cliente/administrador)
- Internacionalización (español/inglés)
- Datos de prueba generados con Pillow (imágenes placeholder)
- Panel de administración completo con inlines y búsqueda
