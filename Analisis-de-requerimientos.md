# 📋 Análisis de Requerimientos

## 1. Historias de Usuario

Las historias de usuario siguen el formato estándar:
> **Como** `[rol]` **quiero** `[acción]` **para** `[beneficio]`

---

### 👤 Módulo: Gestión de Usuarios

#### HU-01 — Registro de usuario
- **Descripción:** Como **cliente**, quiero **registrarme en la plataforma** para **poder realizar compras**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - El formulario valida nombre, correo, contraseña y confirmación.
  - El correo no puede estar duplicado en el sistema.
  - Se muestra mensaje de éxito y redirige al login.
  - La contraseña requiere mínimo 8 caracteres.

#### HU-02 — Inicio de sesión
- **Descripción:** Como **cliente**, quiero **iniciar sesión con mi correo y contraseña** para **acceder a mi cuenta**.
- **Actor:** Cliente / Administrador
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Credenciales incorrectas muestran error claro.
  - Tras 5 intentos fallidos la cuenta se bloquea temporalmente.
  - Redirige al catálogo tras login exitoso.

#### HU-03 — Recuperación de contraseña
- **Descripción:** Como **cliente**, quiero **recuperar mi contraseña por correo** para **no perder acceso a mi cuenta**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Se envía enlace de recuperación al correo registrado.
  - El enlace expira en 30 minutos.
  - Se puede establecer una nueva contraseña sin conocer la anterior.

#### HU-04 — Editar perfil
- **Descripción:** Como **cliente**, quiero **editar mi perfil** para **mantener mis datos actualizados**.
- **Actor:** Cliente
- **Prioridad:** 🟡 Media
- **Criterios de aceptación:**
  - Puede editar nombre, dirección, teléfono y foto.
  - El correo solo cambia con verificación adicional.
  - Los cambios se guardan con confirmación visual.

#### HU-05 — Historial de compras
- **Descripción:** Como **cliente**, quiero **ver mi historial de compras** para **llevar un registro de mis pedidos anteriores**.
- **Actor:** Cliente
- **Prioridad:** 🟡 Media
- **Criterios de aceptación:**
  - Lista todos los pedidos con fecha, número y estado.
  - Permite ver el detalle de cada pedido.
  - Muestra el monto total de cada compra.

---

### 🧢 Módulo: Catálogo de Productos

#### HU-06 — Ver catálogo
- **Descripción:** Como **cliente**, quiero **ver el catálogo de gorras** para **explorar los productos disponibles**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Muestra imagen, nombre, precio y disponibilidad.
  - Productos sin stock aparecen como "Agotado".
  - La carga es menor a 3 segundos.

#### HU-07 — Filtrar por categoría
- **Descripción:** Como **cliente**, quiero **filtrar productos por categoría** para **encontrar rápidamente el tipo de gorra que busco**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Filtros disponibles: Deportiva, Urbana, Personalizada.
  - Los filtros se pueden combinar.
  - Resultado se actualiza sin recargar la página.

#### HU-08 — Búsqueda de productos
- **Descripción:** Como **cliente**, quiero **buscar productos por nombre o categoría** para **encontrar una gorra específica**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Búsqueda en tiempo real o al presionar Enter.
  - Si no hay resultados, muestra mensaje informativo.
  - Insensible a mayúsculas/minúsculas.

#### HU-09 — Detalle de producto
- **Descripción:** Como **cliente**, quiero **ver el detalle de un producto** para **conocer sus características antes de comprar**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Muestra galería de imágenes, descripción, precio, tallas y stock.
  - Tiene botón "Agregar al carrito".
  - Muestra productos relacionados.

---

### 🛒 Módulo: Sistema de Compras

#### HU-10 — Carrito de compras
- **Descripción:** Como **cliente**, quiero **agregar productos al carrito** para **organizar mis compras antes de pagar**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Puede modificar cantidades y eliminar productos.
  - Subtotal actualizado en tiempo real.
  - El carrito persiste si el usuario cierra y vuelve.

#### HU-11 — Proceso de checkout
- **Descripción:** Como **cliente**, quiero **completar el proceso de checkout** para **formalizar mi pedido**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Solicita dirección de envío y método de pago.
  - Muestra resumen antes de confirmar.
  - Genera número de pedido único tras confirmar.

#### HU-12 — Simulación de pago
- **Descripción:** Como **cliente**, quiero **simular el pago de mi pedido** para **completar la compra en el sistema**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Ofrece al menos 2 métodos simulados (tarjeta, efectivo).
  - Valida formato de los datos ingresados.
  - Muestra confirmación visual y envía notificación.

---

### 📦 Módulo: Trazabilidad de Envíos

#### HU-13 — Rastrear pedido
- **Descripción:** Como **cliente**, quiero **rastrear el estado de mi pedido** para **saber dónde se encuentra mi compra**.
- **Actor:** Cliente
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Línea de tiempo: Pendiente → En preparación → Enviado → En camino → Entregado.
  - Indica fecha y hora de cada cambio de estado.
  - Muestra número de guía simulado.

#### HU-14 — Notificaciones de pedido
- **Descripción:** Como **cliente**, quiero **recibir notificaciones sobre mi pedido** para **estar informado sin ingresar al sistema**.
- **Actor:** Cliente
- **Prioridad:** 🟡 Media
- **Criterios de aceptación:**
  - Notificación al confirmar compra.
  - Notificación al cambiar estado del pedido.
  - Notificación cuando el pedido es despachado.

---

### ⚙️ Módulo: Panel Administrativo

#### HU-15 — Gestionar productos
- **Descripción:** Como **administrador**, quiero **gestionar el catálogo de productos** para **mantener la tienda actualizada**.
- **Actor:** Administrador
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Puede crear, editar y eliminar productos.
  - Puede subir múltiples imágenes por producto.
  - Puede activar/desactivar sin eliminar.

#### HU-16 — Gestionar pedidos
- **Descripción:** Como **administrador**, quiero **gestionar los pedidos del sistema** para **coordinar el proceso de despacho**.
- **Actor:** Administrador
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Lista todos los pedidos con filtros por estado y fecha.
  - Puede cambiar el estado de cualquier pedido.
  - Puede ver el detalle completo de cada pedido.

#### HU-17 — Ver estadísticas de ventas
- **Descripción:** Como **administrador**, quiero **ver estadísticas de ventas** para **tomar decisiones sobre el negocio**.
- **Actor:** Administrador
- **Prioridad:** 🟡 Media
- **Criterios de aceptación:**
  - Muestra ventas totales del mes.
  - Lista productos más vendidos.
  - Gráfica de ventas por período.

#### HU-18 — Controlar stock
- **Descripción:** Como **administrador**, quiero **controlar el stock de productos** para **evitar vender sin inventario**.
- **Actor:** Administrador
- **Prioridad:** 🔴 Alta
- **Criterios de aceptación:**
  - Actualiza stock manualmente.
  - Alerta visual cuando stock < 5 unidades.
  - Bloquea la compra si el stock es 0.

---

## 2. Requerimientos Funcionales

### RF — Usuarios

| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-01 | El sistema permite el registro de nuevos usuarios con validación de datos | Alta |
| RF-02 | El sistema autentica usuarios mediante correo y contraseña | Alta |
| RF-03 | El sistema permite la recuperación de contraseña vía correo electrónico | Alta |
| RF-04 | El sistema diferencia roles: Administrador y Cliente | Alta |
| RF-05 | El sistema permite editar el perfil del usuario | Media |

### RF — Productos

| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-06 | El sistema muestra un catálogo dinámico de productos | Alta |
| RF-07 | El sistema permite filtrar y buscar productos | Alta |
| RF-08 | El sistema muestra el detalle completo de cada producto | Alta |
| RF-09 | El sistema controla el stock en tiempo real | Alta |
| RF-10 | El administrador puede crear, editar y eliminar productos | Alta |

### RF — Compras

| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-11 | El sistema permite agregar y gestionar un carrito de compras | Alta |
| RF-12 | El sistema calcula automáticamente subtotales y total | Alta |
| RF-13 | El sistema genera un número de pedido único por compra | Alta |
| RF-14 | El sistema simula el proceso de pago | Alta |
| RF-15 | El sistema genera confirmación de compra | Alta |

### RF — Envíos y Notificaciones

| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-16 | El sistema registra y actualiza estados de envío | Alta |
| RF-17 | El sistema asigna un número de guía simulado a cada pedido | Media |
| RF-18 | El sistema envía notificaciones automáticas por cambios de estado | Media |

### RF — Panel Administrativo

| ID | Requerimiento | Prioridad |
|----|--------------|-----------|
| RF-19 | El panel admin muestra estadísticas básicas de ventas | Media |
| RF-20 | El admin puede actualizar el estado de los pedidos | Alta |
| RF-21 | El sistema restringe el acceso al panel solo a administradores | Alta |

---

## 3. Requerimientos No Funcionales

| ID | Categoría | Requerimiento | Métrica |
|----|-----------|--------------|---------|
| RNF-01 | Rendimiento | Páginas principales cargan en menos de 3 segundos | Conexión 10 Mbps |
| RNF-02 | Rendimiento | Soporta al menos 50 usuarios concurrentes | Prueba de carga básica |
| RNF-03 | Seguridad | Contraseñas almacenadas con hash bcrypt | No texto plano |
| RNF-04 | Seguridad | Comunicación por HTTPS | Certificado SSL |
| RNF-05 | Seguridad | Protección contra SQL Injection y XSS | ORM + sanitización |
| RNF-06 | Seguridad | Panel admin protegido por autenticación y rol | Middleware de autorización |
| RNF-07 | Usabilidad | Interfaz intuitiva sin experiencia técnica | Navegación sin manual |
| RNF-08 | Usabilidad | Sistema completamente responsivo | Probado en 3 breakpoints |
| RNF-09 | Disponibilidad | Disponibilidad del 95% en entorno académico | Monitoreo básico |
| RNF-10 | Escalabilidad | Arquitectura modular para nuevos módulos | Separación de capas |
| RNF-11 | Mantenibilidad | Código documentado con convenciones del stack | README actualizado |
| RNF-12 | Mantenibilidad | Control de versiones con commits descriptivos | Git con ramas por feature |

