# 📅 Planificación de Sprints — CapStore

## Configuración General de Sprints

| Parámetro | Valor |
|-----------|-------|
| **Duración de Sprint** | 2 semanas (14 días) |
| **Equipo** | 4 personas |
| **Metodología** | Scrum adaptado (académico) |
| **Herramienta de gestión** | GitHub Projects (tablero Kanban) |
| **Reuniones** | Daily asíncrono (comentario en GitHub) + Revisión semanal |

### Columnas del Tablero Kanban

```
📋 Backlog → 🔜 To Do (Sprint) → 🔄 In Progress → 👀 In Review → ✅ Done
```

---

---

# 🏃 SPRINT 1 — Fundamentos del Sistema

**📅 Período:** Semanas 1 y 2
**🎯 Objetivo:** Establecer la base del proyecto: autenticación, estructura de base de datos, catálogo de productos y configuración del entorno de desarrollo.

> Al final del Sprint 1, debe ser posible: registrarse, iniciar sesión, ver el catálogo de gorras y acceder al panel admin básico.

---

## Historias de Usuario Incluidas en Sprint 1

| ID | Historia | Responsable | Puntos de Historia | Prioridad |
|----|----------|-------------|-------------------|-----------|
| HU-01 | Registro de usuario | Backend + Frontend | 5 | 🔴 Alta |
| HU-02 | Inicio de sesión | Backend + Frontend | 5 | 🔴 Alta |
| HU-03 | Recuperación de contraseña | Backend | 3 | 🔴 Alta |
| HU-06 | Ver catálogo de productos | Frontend | 5 | 🔴 Alta |
| HU-07 | Filtrar por categoría | Frontend | 3 | 🔴 Alta |
| HU-08 | Búsqueda de productos | Frontend | 3 | 🔴 Alta |
| HU-15 | Gestionar productos (Admin) | Backend + BD | 8 | 🔴 Alta |
| HU-18 | Controlar stock | BD + Backend | 3 | 🔴 Alta |

**Total de puntos del Sprint 1: 35 puntos**

---

## Tareas Técnicas del Sprint 1

### 🔧 Configuración Inicial (Día 1-2)

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-001 | Crear repositorio GitHub con estructura de carpetas | Líder | ⏳ |
| T-002 | Configurar proyecto React + Vite + Tailwind CSS | Frontend | ⏳ |
| T-003 | Configurar proyecto Node.js + Express | Backend | ⏳ |
| T-004 | Diseñar y crear esquema de base de datos MySQL | BD/QA | ⏳ |
| T-005 | Configurar Sequelize y conexión a MySQL | BD/QA | ⏳ |
| T-006 | Configurar variables de entorno (.env) | Backend | ⏳ |
| T-007 | Configurar GitHub Projects con tablero Kanban | Líder | ⏳ |

### 🔐 Autenticación (HU-01, HU-02, HU-03) — Día 2-6

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-008 | Crear modelo `Usuario` en Sequelize | BD/QA | ⏳ |
| T-009 | Endpoint POST `/api/auth/register` con validación y bcrypt | Backend | ⏳ |
| T-010 | Endpoint POST `/api/auth/login` con JWT | Backend | ⏳ |
| T-011 | Endpoint POST `/api/auth/forgot-password` con Nodemailer | Backend | ⏳ |
| T-012 | Middleware de autenticación JWT | Backend | ⏳ |
| T-013 | Middleware de autorización por roles | Backend | ⏳ |
| T-014 | Pantalla de Registro (formulario + validación) | Frontend | ⏳ |
| T-015 | Pantalla de Login (formulario + manejo de token) | Frontend | ⏳ |
| T-016 | Pantalla de Recuperación de contraseña | Frontend | ⏳ |
| T-017 | Context de autenticación en React (AuthContext) | Frontend | ⏳ |
| T-018 | Rutas protegidas (PrivateRoute) | Frontend | ⏳ |

### 🧢 Catálogo de Productos (HU-06, HU-07, HU-08) — Día 5-10

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-019 | Crear modelo `Producto` en Sequelize | BD/QA | ⏳ |
| T-020 | Crear modelo `Categoria` en Sequelize | BD/QA | ⏳ |
| T-021 | Seeder con datos de prueba (10-15 gorras) | BD/QA | ⏳ |
| T-022 | Endpoint GET `/api/productos` con filtros y búsqueda | Backend | ⏳ |
| T-023 | Endpoint GET `/api/productos/:id` (detalle) | Backend | ⏳ |
| T-024 | Endpoint GET `/api/categorias` | Backend | ⏳ |
| T-025 | Página principal / Landing page | Frontend | ⏳ |
| T-026 | Página de Catálogo con grid de productos | Frontend | ⏳ |
| T-027 | Componente de filtros y búsqueda | Frontend | ⏳ |
| T-028 | Página de Detalle de Producto | Frontend | ⏳ |
| T-029 | Componente Header con navbar responsivo | Frontend | ⏳ |

### ⚙️ Panel Admin — Productos (HU-15, HU-18) — Día 7-12

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-030 | Endpoint POST `/api/admin/productos` (crear) | Backend | ⏳ |
| T-031 | Endpoint PUT `/api/admin/productos/:id` (editar) | Backend | ⏳ |
| T-032 | Endpoint DELETE `/api/admin/productos/:id` | Backend | ⏳ |
| T-033 | Endpoint PATCH `/api/admin/productos/:id/stock` | Backend | ⏳ |
| T-034 | Página Panel Admin — Lista de productos | Frontend | ⏳ |
| T-035 | Formulario de creación/edición de producto | Frontend | ⏳ |
| T-036 | Indicador visual de stock bajo | Frontend | ⏳ |

### 🧪 Pruebas Sprint 1 — Día 12-14

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-037 | Pruebas funcionales de autenticación | BD/QA | ⏳ |
| T-038 | Pruebas funcionales del catálogo | BD/QA | ⏳ |
| T-039 | Pruebas de responsividad (móvil, tablet, desktop) | BD/QA | ⏳ |
| T-040 | Revisión y corrección de bugs encontrados | Todo el equipo | ⏳ |

---

## Entregable del Sprint 1

Al finalizar el Sprint 1, el equipo debe tener:

- [x] Repositorio configurado con estructura correcta
- [ ] Base de datos creada con tablas: `usuarios`, `productos`, `categorias`
- [ ] API de autenticación funcional (registro, login, recuperación)
- [ ] Catálogo de productos con filtros y búsqueda
- [ ] Panel admin para gestión de productos
- [ ] Interfaz responsiva para las pantallas desarrolladas
- [ ] Wiki del repositorio con documentación actualizada

---

## Esquema de Base de Datos — Sprint 1

```sql
-- Tablas que deben existir al final del Sprint 1

CREATE TABLE categorias (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(50) NOT NULL,        -- Deportiva, Urbana, Personalizada
  descripcion TEXT,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);

CREATE TABLE productos (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(100) NOT NULL,
  descripcion TEXT,
  precio DECIMAL(10,2) NOT NULL,
  stock INT DEFAULT 0,
  imagen_url VARCHAR(255),
  categoria_id INT,
  activo BOOLEAN DEFAULT TRUE,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (categoria_id) REFERENCES categorias(id)
);

CREATE TABLE usuarios (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(100) NOT NULL,
  correo VARCHAR(150) UNIQUE NOT NULL,
  password_hash VARCHAR(255) NOT NULL,
  rol ENUM('cliente', 'admin') DEFAULT 'cliente',
  telefono VARCHAR(20),
  direccion TEXT,
  reset_token VARCHAR(255),
  reset_token_expiry DATETIME,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP
);
```

---

## Criterios de Aceptación del Sprint 1

Para dar el Sprint 1 por completado se debe cumplir:

1. ✅ Un usuario puede registrarse y recibir confirmación.
2. ✅ Un usuario puede iniciar sesión y obtener un token JWT.
3. ✅ El catálogo muestra los productos con imagen, nombre y precio.
4. ✅ Se puede filtrar por categoría y buscar por nombre.
5. ✅ Un admin puede crear, editar y eliminar productos desde el panel.
6. ✅ Todas las pantallas funcionan correctamente en mobile.
7. ✅ No hay errores críticos en consola del navegador.

---

---

# 🏃 SPRINT 2 — Flujo de Compra y Trazabilidad

**📅 Período:** Semanas 3 y 4
**🎯 Objetivo:** Implementar el flujo completo de compra, el sistema de pedidos, trazabilidad de envíos y notificaciones automáticas.

> Al final del Sprint 2, debe ser posible: agregar productos al carrito, realizar una compra simulada, ver el estado del pedido y recibir notificaciones.

---

## Historias de Usuario Incluidas en Sprint 2

| ID | Historia | Responsable | Puntos de Historia | Prioridad |
|----|----------|-------------|-------------------|-----------|
| HU-04 | Editar perfil de usuario | Frontend + Backend | 3 | 🟡 Media |
| HU-05 | Historial de compras | Frontend + Backend | 5 | 🟡 Media |
| HU-09 | Detalle completo de producto | Frontend | 3 | 🔴 Alta |
| HU-10 | Carrito de compras | Frontend + Backend | 8 | 🔴 Alta |
| HU-11 | Proceso de checkout | Frontend + Backend | 8 | 🔴 Alta |
| HU-12 | Simulación de pago | Frontend + Backend | 5 | 🔴 Alta |
| HU-13 | Rastrear estado de pedido | Frontend + Backend | 8 | 🔴 Alta |
| HU-14 | Notificaciones automáticas | Backend | 5 | 🟡 Media |
| HU-16 | Gestionar pedidos (Admin) | Frontend + Backend | 5 | 🔴 Alta |
| HU-17 | Estadísticas de ventas (Admin) | Frontend + BD | 5 | 🟡 Media |

**Total de puntos del Sprint 2: 55 puntos**

---

## Tareas Técnicas del Sprint 2

### 🛒 Sistema de Carrito (HU-09, HU-10) — Día 1-5

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-041 | Context de carrito en React (CartContext) | Frontend | ⏳ |
| T-042 | Componente Carrito (sidebar o página) | Frontend | ⏳ |
| T-043 | Lógica: agregar, quitar, modificar cantidad | Frontend | ⏳ |
| T-044 | Cálculo automático de subtotal y total | Frontend | ⏳ |
| T-045 | Persistencia del carrito (localStorage o BD) | Frontend | ⏳ |
| T-046 | Página detalle de producto completa con galería | Frontend | ⏳ |
| T-047 | Validación de stock al agregar al carrito | Frontend + Backend | ⏳ |

### 📦 Sistema de Pedidos (HU-11, HU-12) — Día 3-8

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-048 | Crear modelo `Pedido` en Sequelize | BD/QA | ⏳ |
| T-049 | Crear modelo `DetallePedido` en Sequelize | BD/QA | ⏳ |
| T-050 | Endpoint POST `/api/pedidos` (crear pedido) | Backend | ⏳ |
| T-051 | Lógica de generación de número de pedido único | Backend | ⏳ |
| T-052 | Reducción automática de stock al confirmar pedido | Backend | ⏳ |
| T-053 | Página de Checkout (dirección + método de pago) | Frontend | ⏳ |
| T-054 | Pantalla de simulación de pago | Frontend | ⏳ |
| T-055 | Página de Confirmación de compra exitosa | Frontend | ⏳ |

### 📍 Trazabilidad de Envíos (HU-13) — Día 5-10

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-056 | Crear modelo `EstadoPedido` / `HistorialEnvio` | BD/QA | ⏳ |
| T-057 | Endpoint GET `/api/pedidos/:id/estado` | Backend | ⏳ |
| T-058 | Generación de número de guía simulado | Backend | ⏳ |
| T-059 | Endpoint PATCH `/api/admin/pedidos/:id/estado` | Backend | ⏳ |
| T-060 | Componente Timeline de estados del pedido | Frontend | ⏳ |
| T-061 | Página de Seguimiento de Pedido | Frontend | ⏳ |

### 🔔 Notificaciones (HU-14) — Día 6-10

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-062 | Servicio de correo con Nodemailer | Backend | ⏳ |
| T-063 | Plantilla HTML: confirmación de compra | Backend | ⏳ |
| T-064 | Plantilla HTML: cambio de estado del pedido | Backend | ⏳ |
| T-065 | Trigger de correo al confirmar pedido | Backend | ⏳ |
| T-066 | Trigger de correo al actualizar estado (admin) | Backend | ⏳ |

### 👤 Perfil e Historial (HU-04, HU-05) — Día 7-11

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-067 | Endpoint GET `/api/usuarios/perfil` | Backend | ⏳ |
| T-068 | Endpoint PUT `/api/usuarios/perfil` | Backend | ⏳ |
| T-069 | Endpoint GET `/api/pedidos/mis-pedidos` | Backend | ⏳ |
| T-070 | Página de Perfil de Usuario (edición) | Frontend | ⏳ |
| T-071 | Página de Historial de Compras | Frontend | ⏳ |

### ⚙️ Panel Admin — Pedidos y Estadísticas (HU-16, HU-17) — Día 8-12

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-072 | Endpoint GET `/api/admin/pedidos` (con filtros) | Backend | ⏳ |
| T-073 | Endpoint GET `/api/admin/estadisticas` | Backend | ⏳ |
| T-074 | Página Admin — Gestión de Pedidos | Frontend | ⏳ |
| T-075 | Cambio de estado de pedido desde panel admin | Frontend | ⏳ |
| T-076 | Página Admin — Dashboard con estadísticas | Frontend | ⏳ |
| T-077 | Gráfica de ventas por período (Chart.js o Recharts) | Frontend | ⏳ |

### 🧪 Pruebas Sprint 2 — Día 12-14

| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-078 | Prueba del flujo completo de compra end-to-end | BD/QA | ⏳ |
| T-079 | Prueba de cambio de estados de pedido | BD/QA | ⏳ |
| T-080 | Prueba de envío de notificaciones | BD/QA | ⏳ |
| T-081 | Pruebas de seguridad: rutas protegidas, roles | BD/QA | ⏳ |
| T-082 | Pruebas de responsividad en todas las pantallas nuevas | BD/QA | ⏳ |
| T-083 | Corrección de bugs y ajustes finales | Todo el equipo | ⏳ |

---

## Esquema de Base de Datos — Sprint 2

```sql
-- Tablas adicionales al final del Sprint 2

CREATE TABLE pedidos (
  id INT PRIMARY KEY AUTO_INCREMENT,
  numero_pedido VARCHAR(20) UNIQUE NOT NULL,   -- Ej: ORD-20240301-0001
  usuario_id INT NOT NULL,
  estado ENUM('pendiente','en_preparacion','enviado','en_camino','entregado') DEFAULT 'pendiente',
  numero_guia VARCHAR(50),                      -- Guía simulada
  direccion_envio TEXT NOT NULL,
  metodo_pago VARCHAR(50),
  total DECIMAL(10,2) NOT NULL,
  created_at TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (usuario_id) REFERENCES usuarios(id)
);

CREATE TABLE detalle_pedido (
  id INT PRIMARY KEY AUTO_INCREMENT,
  pedido_id INT NOT NULL,
  producto_id INT NOT NULL,
  cantidad INT NOT NULL,
  precio_unitario DECIMAL(10,2) NOT NULL,
  subtotal DECIMAL(10,2) NOT NULL,
  FOREIGN KEY (pedido_id) REFERENCES pedidos(id),
  FOREIGN KEY (producto_id) REFERENCES productos(id)
);

CREATE TABLE historial_envio (
  id INT PRIMARY KEY AUTO_INCREMENT,
  pedido_id INT NOT NULL,
  estado VARCHAR(50) NOT NULL,
  descripcion TEXT,
  fecha TIMESTAMP DEFAULT CURRENT_TIMESTAMP,
  FOREIGN KEY (pedido_id) REFERENCES pedidos(id)
);
```

---

## Entregable del Sprint 2

Al finalizar el Sprint 2, el equipo debe tener:

- [ ] Carrito de compras funcional con persistencia
- [ ] Flujo completo de checkout y simulación de pago
- [ ] Generación de pedidos con número único y guía simulada
- [ ] Trazabilidad de pedidos con línea de tiempo de estados
- [ ] Notificaciones por correo (simuladas con Nodemailer)
- [ ] Panel admin para gestión de pedidos con cambio de estado
- [ ] Dashboard administrativo con estadísticas básicas
- [ ] Perfil de usuario editable con historial de compras
- [ ] Sistema completo integrado y probado

---

## Criterios de Aceptación del Sprint 2

Para dar el Sprint 2 por completado:

1. ✅ Un cliente puede agregar productos al carrito y ver el total actualizado.
2. ✅ Un cliente puede completar el checkout y recibir confirmación con número de pedido.
3. ✅ El cliente puede ver el estado de su pedido con línea de tiempo.
4. ✅ Se envía correo simulado al confirmar la compra.
5. ✅ El admin puede cambiar el estado de un pedido y esto actualiza la vista del cliente.
6. ✅ El admin puede ver estadísticas con gráfica de ventas.
7. ✅ El flujo completo (registro → compra → seguimiento) funciona sin errores.
8. ✅ Todas las vistas son responsivas.

---

---

# 📊 Resumen de Sprints

## Distribución de Trabajo por Persona

| Integrante | Sprint 1 | Sprint 2 | Total Tareas |
|-----------|----------|----------|-------------|
| Líder / Fullstack | T-001, T-007, T-012, T-013, T-047 | T-050, T-051, T-052, T-065, T-066 | ~10 |
| Frontend Dev | T-002, T-014–T-018, T-025–T-029, T-034–T-036 | T-041–T-046, T-053–T-055, T-060–T-061, T-070–T-071, T-074–T-077 | ~22 |
| Backend Dev | T-003, T-006, T-009–T-011, T-022–T-024, T-030–T-033 | T-062–T-066, T-067–T-069, T-072–T-073 | ~18 |
| BD / QA | T-004, T-005, T-008, T-019–T-021, T-037–T-040 | T-048–T-049, T-056, T-058, T-078–T-083 | ~14 |

---

## Cronograma Visual (Gantt Simplificado)

```
SPRINT 1 (Semanas 1-2)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Días:        1  2  3  4  5  6  7  8  9  10 11 12 13 14
             │  │  │  │  │  │  │  │  │  │  │  │  │  │
Config.     [████]
Auth BE          [████████]
Auth FE             [████████]
Catálogo BE              [████████]
Catálogo FE                 [████████████]
Admin CRUD                     [████████]
Pruebas                                  [████████]

SPRINT 2 (Semanas 3-4)
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━

Días:        1  2  3  4  5  6  7  8  9  10 11 12 13 14
             │  │  │  │  │  │  │  │  │  │  │  │  │  │
Carrito FE  [████████]
Pedidos BE        [████████]
Checkout FE          [████████]
Envíos BE               [████████]
Notif. BE                  [████████]
Perfil/Hist.                  [████████]
Admin Ped.                       [████████]
Pruebas                                  [████████]
```

---

## Definición de Hecho (Definition of Done)

Una historia de usuario se considera **Terminada** cuando:

- [ ] El código está en la rama correspondiente y el PR fue aprobado.
- [ ] La funcionalidad fue probada manualmente por QA.
- [ ] La pantalla funciona en móvil, tablet y desktop.
- [ ] No hay errores en consola del navegador.
- [ ] El código tiene comentarios en funciones complejas.
- [ ] La Wiki fue actualizada si hubo cambios en el diseño.
