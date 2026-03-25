## 1. Logo del Equipo

**Logo fondo blanco**

<img width="539" height="213" alt="image" src="https://github.com/user-attachments/assets/a0b44f5d-a723-400c-91ae-806dca934a84" />


**Logo fondo negro**

<img width="535" height="207" alt="image" src="https://github.com/user-attachments/assets/9171a950-fee8-48d5-9fdc-c331d08f85f2" />


**Logo icono**

<img width="130" height="135" alt="image" src="https://github.com/user-attachments/assets/068e4933-053f-4694-8468-9aed1364f660" />


---

## 2. Modelo Verbal Definitivo

### ¿En qué consiste el proyecto?

UNLABELED es una plataforma web de e-commerce de ropa multimarca, concebida como un distribuidor centralizado de prendas nuevas de diferentes marcas y rangos de precio. A diferencia de un marketplace, las marcas no interactúan directamente con la plataforma; en su lugar, UNLABELED actúa como tienda única, encargándose de la gestión completa del catálogo, inventario y precios de los productos ofrecidos.

La aplicación permite a los clientes explorar, buscar, filtrar y comparar prendas según criterios como marca, categoría, talla y precio, facilitando una experiencia de compra clara, organizada y eficiente desde un único punto de acceso.

### Alcance del Proyecto

**Funcionalidades para clientes**

- Registro e inicio de sesión de usuarios.
- Navegación por el catálogo de productos.
- Búsqueda y filtrado por marca, categoría, talla y rango de precios.
- Visualización detallada de productos (descripción, imágenes, precio, tallas disponibles).
- Carrito de compras y proceso de compra seguro.
- Gestión básica del perfil del usuario.

**Funcionalidades para administrador**

- Autenticación como administrador del sistema.
- Gestión completa del catálogo de productos: creación, edición y eliminación de productos.
- Asignación de marca, categoría, talla y precio.
- Carga y administración de imágenes.
- Control de inventario por producto y talla.
- Administración de usuarios clientes.

### Actores Involucrados

**Cliente:** usuario final que accede a la plataforma para explorar productos, compararlos y realizar compras.

**Administrador de UNLABELED:** rol encargado de la gestión integral del sistema, incluyendo el catálogo de productos, inventario, precios, pedidos y usuarios.

### Beneficio de la Propuesta

**Para los clientes:** una experiencia de compra unificada donde pueden acceder a múltiples marcas desde una sola plataforma, con herramientas de filtrado y comparación que simplifican la toma de decisiones.

**Para UNLABELED:** control total del catálogo, precios e inventario, permitiendo una operación ordenada, coherente y alineada con la identidad de la tienda.

**A nivel técnico:** una arquitectura más simple y controlada que un marketplace, ideal para escalar el sistema y mantener la consistencia de datos.

---

## 3. Diagrama de Clases

<img width="872" height="734" alt="Diagrama de clases UNLABELED_V2 drawio" src="https://github.com/user-attachments/assets/b5f1ff28-8980-476b-9ec6-dabe46e009cc" />

---

## 4. Diagrama de Arquitectura
```mermaid
flowchart TD
    Cliente["Navegador del Cliente\n(HTTP Request)"]

    subgraph Servidor ["Servidor Django (Docker — unlabeled_web)"]
        direction TB
        V["VISTA (View)\nCBV: ListView, DetailView, View\nCheckoutView, CartAddView, PerfilView"]
        M["MODELO (Model)\nProducto, Orden, Carrito\nUsuario, StockPorTalla"]
        T["TEMPLATE (Template)\nHTML — extienden core/base.html\nproduct_list, checkout, cart_detail"]
    end

    DB[("Base de Datos\nPostgreSQL 15\n(unlabeled_db)")]

    Cliente -->|"HTTP Request (GET/POST)"| V
    V -->|"Consulta / Escribe"| M
    M -->|"ORM (psycopg2)"| DB
    DB -->|"Datos"| M
    M -->|"Contexto"| V
    V -->|"Renderiza"| T
    T -->|"HTTP Response (HTML)"| Cliente
```
