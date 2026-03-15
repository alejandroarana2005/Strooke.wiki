# 🖼️ Mockups — Strooke

Los mockups describen visualmente las pantallas principales del sistema. El diseño sigue un estilo **oscuro, minimalista y urbano**, inspirado en tiendas de streetwear colombianas.

> **Referencia visual:** Mattelsa — fondo oscuro en hero y navbar, fondo gris claro en catálogo, tipografía en mayúsculas, fotografía de producto limpia y botón de acción oscuro.

---

## 🎨 Diseño Oficial en Figma

> ### 👉 [Ver Mockups en Figma](https://www.figma.com/make/RbShT7FF3BIIq6sWwJFAM5/Strooke?t=PKzMqX85sNGtKKQl-1)

---

## Pantallas del Sistema

| # | Pantalla | Módulo | Sprint |
|---|----------|--------|--------|
| 01 | Landing page | Público | Sprint 1 |
| 02 | Catálogo con filtros y búsqueda | Productos | Sprint 1 |
| 03 | Detalle del producto | Productos | Sprint 1 |
| 04 | Login y Registro | Autenticación | Sprint 1 |
| 05 | Carrito de compras | Compras | Sprint 2 |
| 06 | Checkout con PSE | Compras | Sprint 2 |
| 07 | Perfil e historial | Usuario | Sprint 2 |
| 08 | Seguimiento de pedido | Envíos | Sprint 2 |
| 09 | Panel Administrador | Admin | Sprint 1-2 |

---

## 01 — Landing Page

**Objetivo:** Primera impresión de la tienda. Captar la atención del visitante y dirigirlo al catálogo.

**Elementos de la pantalla:**
- Barra de anuncio superior (envío gratis, promociones)
- Navbar oscuro con: categorías a la izquierda, logo centrado, íconos de cuenta / buscar / carrito a la derecha
- Hero section con fondo negro, título en mayúsculas, subtítulo y botón "VER COLECCIÓN"
- Sección "NEW IN" con grid de 4 columnas mostrando los productos más recientes
- Footer oscuro con links a redes sociales, WhatsApp y contacto

**Comportamiento:**
- El botón del carrito muestra la cantidad de productos en tiempo real
- El hero puede tener una imagen de fondo con modelos usando gorras
- Los productos en el grid redirigen al detalle del producto al hacer clic

---

## 02 — Catálogo con Filtros y Búsqueda

**Objetivo:** Permitir al usuario explorar y encontrar productos fácilmente.

**Elementos de la pantalla:**
- Navbar completo (igual al landing)
- Barra de búsqueda por nombre o categoría en la parte superior
- Fila de filtros rápidos: TODOS / DEPORTIVAS / URBANAS / PERSONALIZADAS / SALE
- Contador de resultados y selector de orden (relevancia, precio, nuevo)
- Grid de 4 columnas con tarjetas de producto: imagen, nombre, precio
- Productos agotados muestran badge "AGOTADO" en lugar de precio activo

**Comportamiento:**
- Los filtros se aplican sin recargar la página
- La búsqueda responde en tiempo real o al presionar Enter
- Al hacer clic en una tarjeta redirige al detalle del producto

---

## 03 — Detalle del Producto

**Objetivo:** Mostrar toda la información del producto antes de la compra.

**Elementos de la pantalla:**
- Galería de imágenes: vista frontal grande + miniaturas lateral y trasera
- Columna derecha con: código de item, nombre en mayúsculas, precio
- Selector de talla (S / M / L / XL) con talla activa resaltada
- Botón "AGREGAR AL CARRITO" oscuro y prominente
- Íconos informativos: envíos a todo el país, pago seguro PSE, stock disponible
- Sección "SOBRE EL PRODUCTO" con descripción y materiales

**Comportamiento:**
- Si no hay stock, el botón cambia a "AGOTADO" y se deshabilita
- Si el usuario no está logueado, al hacer clic en el botón redirige al login
- Al agregar al carrito aparece un toast de confirmación

---

## 04 — Login y Registro

**Objetivo:** Autenticar usuarios existentes y permitir la creación de nuevas cuentas.

**Elementos — Login:**
- Logo de Strooke centrado en navbar
- Campo de correo electrónico
- Campo de contraseña con opción "¿Olvidaste tu contraseña?"
- Botón "INICIAR SESIÓN"
- Link a la pantalla de registro

**Elementos — Registro:**
- Campo de nombre completo
- Campo de correo electrónico
- Campo de contraseña (mínimo 8 caracteres)
- Botón "CREAR CUENTA"
- Link a la pantalla de login

**Comportamiento:**
- Errores de validación se muestran debajo de cada campo
- Tras login exitoso redirige al catálogo (cliente) o panel admin (administrador)
- Tras registro exitoso redirige al login con mensaje de confirmación

---

## 05 — Carrito de Compras

**Objetivo:** Revisar los productos seleccionados y proceder al pago.

**Elementos de la pantalla:**
- Lista de productos con: miniatura, nombre, talla, precio unitario
- Controles de cantidad (− cantidad +) por producto
- Botón de eliminar producto
- Resumen: subtotal, costo de envío, total
- Botón "PROCEDER AL PAGO" oscuro
- Botón "SEGUIR COMPRANDO" con borde

**Comportamiento:**
- El subtotal y total se actualizan en tiempo real al cambiar cantidades
- El carrito persiste si el usuario cierra el navegador y vuelve
- Si el carrito está vacío muestra mensaje y botón para ir al catálogo

---

## 06 — Checkout con PSE

**Objetivo:** Recopilar la información de envío y procesar el pago mediante PSE.

**Elementos de la pantalla:**
- Columna izquierda — Dirección de envío: nombre, dirección, ciudad, teléfono
- Columna izquierda — Método de pago PSE: selector de banco, tipo de persona (Natural / Jurídica), número de documento
- Columna derecha — Resumen del pedido: lista de productos, subtotal, envío, total
- Botón "IR A PSE" que redirige al portal del banco seleccionado
- Texto informativo: "Serás redirigido al portal de tu banco"

**Comportamiento:**
- Campos vacíos se resaltan al intentar continuar sin completarlos
- Al confirmar, el sistema crea el pedido en estado "pendiente" antes de redirigir a PSE
- Al volver de PSE el sistema muestra pantalla de resultado: aprobado / pendiente / rechazado

---

## 07 — Perfil e Historial de Compras

**Objetivo:** Permitir al usuario gestionar su cuenta y ver sus pedidos anteriores.

**Elementos de la pantalla:**
- Header oscuro con avatar de iniciales, nombre y correo del usuario
- Pestañas: MIS PEDIDOS / MIS DATOS / DIRECCIÓN
- Lista de pedidos con: número de orden, fecha, total y estado (badge de color)
  - Verde: ENTREGADO
  - Azul: EN CAMINO
  - Amarillo: EN PREPARACIÓN / PENDIENTE
- Flecha de navegación para ver el detalle de cada pedido

**Comportamiento:**
- Al hacer clic en un pedido redirige a la pantalla de seguimiento
- En la pestaña "MIS DATOS" el usuario puede editar nombre, teléfono y dirección
- Los cambios se guardan con confirmación visual

---

## 08 — Seguimiento de Pedido

**Objetivo:** Mostrar el estado actual y el historial de estados de un pedido.

**Elementos de la pantalla:**
- Número de pedido y número de guía simulado
- Línea de tiempo vertical con los 5 estados:
  1. Pedido confirmado ✅
  2. En preparación ✅
  3. Enviado ✅
  4. En camino 🔄 (estado actual)
  5. Entregado ⏳ (pendiente)
- Cada estado muestra fecha y hora del cambio
- Detalle del pedido: productos, cantidades y total pagado

**Comportamiento:**
- Los estados completados se muestran con punto negro sólido
- El estado actual se muestra con punto gris oscuro
- Los estados pendientes se muestran con punto gris claro
- Cada cambio de estado dispara un correo de notificación al cliente

---

## 09 — Panel Administrador

**Objetivo:** Gestionar productos, pedidos, inventario y ver estadísticas del negocio.

**Elementos de la pantalla:**
- Navbar oscuro con logo + "ADMIN" y botón de cerrar sesión
- Sidebar izquierdo oscuro con menú: DASHBOARD / PEDIDOS / PRODUCTOS / USUARIOS / INVENTARIO
- Área principal — Dashboard:
  - Tarjetas de estadísticas: ventas del mes, pedidos activos, total de productos
  - Tabla de últimos pedidos: número, cliente, total, estado (badge de color)
  - Botones de acción rápida por pedido: cambiar estado

**Sub-pantallas del panel:**
- **Productos:** tabla con acciones crear / editar / eliminar / activar
- **Pedidos:** lista filtrable por estado y fecha, con cambio de estado por desplegable
- **Inventario:** tabla de productos con stock actual y alerta para stock bajo (< 5 unidades)

**Comportamiento:**
- Solo accesible para usuarios con rol "admin"
- Al cambiar el estado de un pedido se envía correo automático al cliente
- Las estadísticas se calculan en tiempo real desde la base de datos

---

## Paleta de Colores

| Uso | Color | Referencia |
|-----|-------|-----------|
| Fondo hero / navbar | `#111111` | Negro urbano |
| Fondo secciones | `#F5F5F3` | Gris claro |
| Botón principal | `#111111` + texto blanco | Botón oscuro |
| Texto principal | `#111111` | Negro |
| Texto secundario | `#888888` | Gris |
| Badge entregado | `#D1FAE5` / `#065F46` | Verde |
| Badge en camino | `#DBEAFE` / `#1E40AF` | Azul |
| Badge pendiente | `#FEF3C7` / `#92400E` | Amarillo |

---

*Mockups elaborados con referencia en Mattelsa — Strooke · Avance 1: Análisis y Diseño del Sistema*
