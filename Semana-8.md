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
