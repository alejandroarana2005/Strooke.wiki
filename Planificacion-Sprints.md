# 📅 Planificación de Sprints — Strooke
 
## Configuración General de Sprints
 
| Parámetro | Valor |
|-----------|-------|
| **Duración de Sprint** | 2 semanas (14 días) |
| **Equipo** | 4 personas |
| **Metodología** | Scrum |
| **Herramienta de gestión** | GitHub Projects (tablero Kanban) |
| **Reuniones** | Diarias (Asincrónicas) + Revisión semanal |
 
### Columnas del Tablero Kanban
 
```
Backlog → To Do (Sprint) → In Progress → In Review → Done
```
 
---
 
# 🏃 SPRINT 1 — Análisis y Diseño del Sistema
 
**📅 Período:** Semanas 1 y 2
**🎯 Objetivo:** Documentar, analizar y diseñar el sistema completo antes de comenzar el desarrollo. Este sprint corresponde al **Avance 1** del curso.
 
> Al final del Sprint 1, el equipo debe tener toda la documentación lista: requerimientos, diseño, diagramas, mockups y actas firmadas.
 
---
 
## Entregables del Sprint 1
 
| # | Entregable | Responsable | Estado |
|---|-----------|-------------|--------|
| E-01 | Historias de usuario (18 HU con criterios de aceptación) | Product Owner | ✅ |
| E-02 | Requerimientos funcionales (21 RF priorizados) | Product Owner | ✅ |
| E-03 | Requerimientos no funcionales (12 RNF con métricas) | Product Owner | ✅ |
| E-04 | Stack tecnológico justificado | Líder | ✅ |
| E-05 | Roles del equipo definidos | Líder | ✅ |
| E-06 | User Flow (4 flujos: registro, catálogo, compra, seguimiento) | Product Owner | ✅ |
| E-07 | Mockups de las 9 pantallas principales | Frontend | ✅ |
| E-08 | Diagrama de casos de uso | BD/QA | ✅ |
| E-09 | Diagrama de clases | BD/QA | ✅ |
| E-10 | Diagramas de secuencia (login, compra PSE, seguimiento) | BD/QA | ✅ |
| E-11 | Acta de reunión con cliente firmada | Product Owner | ✅ |
| E-12 | Wiki del repositorio completa | Líder | ✅ |
| E-13 | Repositorio GitHub con estructura inicial | Líder | ✅ |
| E-14 | Planificación de Sprints | Líder | ✅ |
 
---
 
## Tareas del Sprint 1
 
### 📋 Análisis de Requerimientos — Día 1-4
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-001 | Entrevista con el cliente (Jerónimo Díaz) | Product Owner | ✅ |
| T-002 | Redactar acta de reunión con cliente | Product Owner | ✅ |
| T-003 | Definir historias de usuario con criterios de aceptación | Product Owner | ✅ |
| T-004 | Listar requerimientos funcionales priorizados | Product Owner | ✅ |
| T-005 | Listar requerimientos no funcionales con métricas | Product Owner | ✅ |
| T-006 | Definir actores y roles del sistema | Product Owner | ✅ |
 
### 🔄 Diseño del Sistema — Día 3-8
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-007 | Elaborar User Flow (4 flujos principales) | Product Owner | ✅ |
| T-008 | Diseñar mockups de las 9 pantallas en Figma | Frontend | ✅ |
| T-009 | Crear diagrama de casos de uso (UML) | BD/QA | ✅ |
| T-010 | Crear diagrama de clases (UML) | BD/QA | ✅ |
| T-011 | Crear diagramas de secuencia (UML) | BD/QA | ✅ |
 
### ⚙️ Configuración del Proyecto — Día 5-10
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-012 | Crear repositorio GitHub con estructura de carpetas | Líder | ✅ |
| T-013 | Configurar proyecto React + Vite + Tailwind CSS | Frontend | ✅ |
| T-014 | Configurar proyecto Node.js + Express | Backend | ✅ |
| T-015 | Definir stack tecnológico y justificación | Líder | ✅ |
| T-016 | Definir convenciones de Git (ramas, commits, PRs) | Líder | ✅ |
| T-017 | Configurar GitHub Projects con tablero Kanban | Líder | ✅ |
 
### 📚 Documentación Wiki — Día 8-14
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-018 | Crear Wiki del repositorio (página Home) | Líder | ✅ |
| T-019 | Documentar análisis de requerimientos en Wiki | Product Owner | ✅ |
| T-020 | Documentar stack tecnológico en Wiki | Líder | ✅ |
| T-021 | Documentar roles del equipo en Wiki | Líder | ✅ |
| T-022 | Subir User Flow PDF a docs/ y enlazar en Wiki | Product Owner | ✅ |
| T-023 | Subir Mockups a Figma y enlazar en Wiki | Frontend | ✅ |
| T-024 | Subir diagramas UML a docs/ y enlazar en Wiki | BD/QA | ✅ |
| T-025 | Subir acta de reunión a docs/ y enlazar en Wiki | Product Owner | ✅ |
| T-026 | Documentar planificación de sprints en Wiki | Líder | ✅ |
| T-027 | Documentar gestión de riesgos en Wiki | Líder | ✅ |
| T-028 | Documentar guía de instalación en Wiki | Backend | ✅ |
 
---
 
## Criterios de Aceptación del Sprint 1
 
1. ✅ El acta de reunión con el cliente está firmada y subida al repositorio.
2. ✅ Las 18 historias de usuario tienen criterios de aceptación definidos.
3. ✅ Los diagramas UML (casos de uso, clases y secuencia) están completos.
4. ✅ Los mockups de las 9 pantallas están diseñados en Figma.
5. ✅ El User Flow cubre los 4 flujos principales del sistema.
6. ✅ La Wiki tiene todas las páginas documentadas con sus enlaces.
7. ✅ El repositorio tiene la estructura de carpetas correcta.
8. ✅ El entorno de desarrollo (React + Node.js) está configurado y funcionando.
---
 
---
 
# 🏃 SPRINT 2 — Autenticación y Catálogo
 
**📅 Período:** Semanas 3 y 4
**🎯 Objetivo:** Configurar la base de datos, implementar el sistema de autenticación completo y desarrollar el catálogo de productos con filtros, búsqueda y detalle.
 
> Al final del Sprint 2, debe ser posible: registrarse, iniciar sesión, recuperar contraseña, ver el catálogo con filtros, ver el detalle de un producto y navegar con un navbar responsivo.
 
---
 
## Historias de Usuario Incluidas en Sprint 2
 
| ID | Historia | Responsable | Puntos | Prioridad |
|----|----------|-------------|--------|-----------|
| HU-01 | Registro de usuario | Backend + Frontend | 5 | 🔴 Alta |
| HU-02 | Inicio de sesión | Backend + Frontend | 5 | 🔴 Alta |
| HU-03 | Recuperación de contraseña | Backend | 3 | 🔴 Alta |
| HU-06 | Ver catálogo de productos | Frontend | 5 | 🔴 Alta |
| HU-07 | Filtrar por categoría | Frontend | 3 | 🔴 Alta |
| HU-08 | Búsqueda de productos | Frontend | 3 | 🔴 Alta |
| HU-09 | Detalle completo de producto | Frontend | 3 | 🔴 Alta |
 
**Total de puntos del Sprint 2: 27 puntos**
 
---
 
## Tareas Técnicas del Sprint 2
 
### 🔧 Configuración Inicial — Día 1-2
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-029 | Crear base de datos MySQL (strooke_db) | BD/QA | ⏳ |
| T-030 | Configurar Sequelize y conexión a MySQL | BD/QA | ⏳ |
| T-031 | Configurar variables de entorno (.env) | Backend | ⏳ |
| T-032 | Configurar GitHub Projects con tablero Kanban | Líder | ⏳ |
 
### 🔐 Autenticación (HU-01, HU-02, HU-03) — Día 2-8
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-033 | Crear modelo `Usuario` en Sequelize | BD/QA | ⏳ |
| T-034 | Endpoint POST `/api/auth/register` con bcrypt | Backend | ⏳ |
| T-035 | Endpoint POST `/api/auth/login` con JWT | Backend | ⏳ |
| T-036 | Endpoint POST `/api/auth/forgot-password` con Nodemailer | Backend | ⏳ |
| T-037 | Middleware de autenticación JWT | Líder | ⏳ |
| T-038 | Middleware de autorización por roles | Líder | ⏳ |
| T-039 | Pantalla de Registro (formulario + validación) | Frontend | ⏳ |
| T-040 | Pantalla de Login (formulario + manejo de token) | Frontend | ⏳ |
| T-041 | Pantalla de Recuperación de contraseña | Frontend | ⏳ |
| T-042 | AuthContext en React | Frontend | ⏳ |
| T-043 | Rutas protegidas (PrivateRoute) | Frontend | ⏳ |
 
### 🧢 Catálogo de Productos (HU-06, HU-07, HU-08, HU-09) — Día 6-12
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-044 | Crear modelo `Producto` en Sequelize | BD/QA | ⏳ |
| T-045 | Crear modelo `Categoria` en Sequelize | BD/QA | ⏳ |
| T-046 | Seeder con datos de prueba (10-15 gorras) | BD/QA | ⏳ |
| T-047 | Endpoint GET `/api/productos` con filtros y búsqueda | Backend | ⏳ |
| T-048 | Endpoint GET `/api/productos/:id` (detalle) | Backend | ⏳ |
| T-049 | Endpoint GET `/api/categorias` | Backend | ⏳ |
| T-050 | Landing page | Frontend | ⏳ |
| T-051 | Página de Catálogo con grid de productos | Frontend | ⏳ |
| T-052 | Componente de filtros y búsqueda | Frontend | ⏳ |
| T-053 | Página de Detalle de Producto con galería | Frontend | ⏳ |
| T-054 | Navbar responsivo con contador de carrito | Frontend | ⏳ |
 
### 🧪 Pruebas Sprint 2 — Día 12-14
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-054a | Pruebas funcionales de autenticación | BD/QA | ⏳ |
| T-054b | Pruebas funcionales del catálogo y filtros | BD/QA | ⏳ |
| T-054c | Pruebas de responsividad (móvil, tablet, desktop) | BD/QA | ⏳ |
| T-054d | Corrección de bugs y ajustes finales | Todo el equipo | ⏳ |
 
---
 
## Esquema de Base de Datos — Sprint 2
 
```sql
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
 
CREATE TABLE categorias (
  id INT PRIMARY KEY AUTO_INCREMENT,
  nombre VARCHAR(50) NOT NULL,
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
```
 
---
 
## Criterios de Aceptación del Sprint 2
 
1. ✅ Un usuario puede registrarse y recibir confirmación.
2. ✅ Un usuario puede iniciar sesión y el sistema lo redirige según su rol.
3. ✅ Un usuario puede solicitar recuperación de contraseña.
4. ✅ Las rutas protegidas bloquean el acceso a usuarios no autenticados.
5. ✅ El catálogo muestra productos con imagen, nombre y precio.
6. ✅ Se puede filtrar por categoría y buscar por nombre.
7. ✅ El detalle del producto muestra galería, descripción, tallas y stock.
8. ✅ El navbar es responsivo y funciona en móvil, tablet y desktop.
---
 
## Distribución de Trabajo — Sprint 2
 
| Integrante | Tareas |
|-----------|--------|
| **Product Owner** | Validación de criterios de aceptación |
| **Líder / Fullstack** | T-037, T-038 |
| **Frontend Dev** | T-039–T-043, T-050–T-054 |
| **Backend Dev** | T-034–T-036, T-047–T-049 |
| **BD / QA** | T-029–T-030, T-033, T-044–T-046, T-054a–T-054d |
 
---
 
---
 
# 🏃 SPRINT 3 — Carrito, Compras, Envíos y Panel Admin
 
**📅 Período:** Semanas 5 y 6
**🎯 Objetivo:** Implementar el flujo completo de compra con PSE, trazabilidad de envíos, notificaciones automáticas, perfil de usuario e historial, y el panel administrativo completo.
 
> Al final del Sprint 3, debe ser posible: agregar productos al carrito, realizar una compra con PSE, rastrear el pedido, recibir notificaciones y gestionar todo desde el panel admin.
 
---
 
## Historias de Usuario Incluidas en Sprint 3
 
| ID | Historia | Responsable | Puntos | Prioridad |
|----|----------|-------------|--------|-----------|
| HU-04 | Editar perfil de usuario | Frontend + Backend | 3 | 🟡 Media |
| HU-05 | Historial de compras | Frontend + Backend | 5 | 🟡 Media |
| HU-10 | Carrito de compras (sidebar) | Frontend + Backend | 8 | 🔴 Alta |
| HU-11 | Proceso de checkout | Frontend + Backend | 8 | 🔴 Alta |
| HU-12 | Pago con PSE | Frontend + Backend | 5 | 🔴 Alta |
| HU-13 | Rastrear estado del pedido | Frontend + Backend | 8 | 🔴 Alta |
| HU-14 | Notificaciones automáticas | Backend | 5 | 🟡 Media |
| HU-15 | Gestionar productos (Admin) | Backend + BD | 8 | 🔴 Alta |
| HU-16 | Gestionar pedidos (Admin) | Frontend + Backend | 5 | 🔴 Alta |
| HU-17 | Estadísticas de ventas (Admin) | Frontend + BD | 5 | 🟡 Media |
| HU-18 | Controlar stock | BD + Backend | 3 | 🔴 Alta |
 
**Total de puntos del Sprint 3: 63 puntos**
 
---
 
## Tareas Técnicas del Sprint 3
 
### 🛒 Carrito y Compra (HU-10, HU-11, HU-12) — Día 1-7
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-055 | CartContext en React | Frontend | ⏳ |
| T-056 | Sidebar de carrito deslizante | Frontend | ⏳ |
| T-057 | Lógica: agregar, quitar, modificar cantidad | Frontend | ⏳ |
| T-058 | Cálculo automático de subtotal y total | Frontend | ⏳ |
| T-059 | Persistencia del carrito (localStorage) | Frontend | ⏳ |
| T-060 | Validación de stock al agregar al carrito | Frontend + Líder | ⏳ |
| T-061 | Crear modelo `Pedido` en Sequelize | BD/QA | ⏳ |
| T-062 | Crear modelo `DetallePedido` en Sequelize | BD/QA | ⏳ |
| T-063 | Endpoint POST `/api/pedidos` (crear pedido) | Líder | ⏳ |
| T-064 | Lógica de generación de número de pedido único | Líder | ⏳ |
| T-065 | Reducción automática de stock al confirmar pedido | Líder | ⏳ |
| T-066 | Página de Checkout (dirección + PSE) | Frontend | ⏳ |
| T-067 | Integración con PSE (ePayco o PlacetoPay sandbox) | Backend | ⏳ |
| T-068 | Pantalla de resultado de pago (3 estados) | Frontend | ⏳ |
 
### 📍 Trazabilidad de Envíos (HU-13) — Día 5-10
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-069 | Crear modelo `HistorialEnvio` en Sequelize | BD/QA | ⏳ |
| T-070 | Endpoint GET `/api/pedidos/:id/estado` | Backend | ⏳ |
| T-071 | Generación de número de guía simulado | Backend | ⏳ |
| T-072 | Endpoint PATCH `/api/admin/pedidos/:id/estado` | Backend | ⏳ |
| T-073 | Componente Timeline de estados del pedido | Frontend | ⏳ |
| T-074 | Página de Seguimiento de Pedido | Frontend | ⏳ |
 
### 🔔 Notificaciones (HU-14) — Día 5-10
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-075 | Servicio de correo con Nodemailer | Backend | ⏳ |
| T-076 | Plantilla HTML: confirmación de compra | Backend | ⏳ |
| T-077 | Plantilla HTML: cambio de estado del pedido | Backend | ⏳ |
| T-078 | Trigger de correo al confirmar pedido | Líder | ⏳ |
| T-079 | Trigger de correo al actualizar estado (admin) | Líder | ⏳ |
 
### 👤 Perfil e Historial (HU-04, HU-05) — Día 7-11
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-080 | Endpoint GET `/api/usuarios/perfil` | Backend | ⏳ |
| T-081 | Endpoint PUT `/api/usuarios/perfil` | Backend | ⏳ |
| T-082 | Endpoint GET `/api/pedidos/mis-pedidos` | Backend | ⏳ |
| T-083 | Página de Perfil de Usuario (edición) | Frontend | ⏳ |
| T-084 | Página de Historial de Compras | Frontend | ⏳ |
 
### ⚙️ Panel Admin (HU-15, HU-16, HU-17, HU-18) — Día 6-12
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-085 | Endpoint POST `/api/admin/productos` (crear) | Backend | ⏳ |
| T-086 | Endpoint PUT `/api/admin/productos/:id` (editar) | Backend | ⏳ |
| T-087 | Endpoint DELETE `/api/admin/productos/:id` | Backend | ⏳ |
| T-088 | Endpoint PATCH `/api/admin/productos/:id/stock` | Backend | ⏳ |
| T-089 | Endpoint GET `/api/admin/pedidos` (con filtros) | Backend | ⏳ |
| T-090 | Endpoint GET `/api/admin/estadisticas` | Backend | ⏳ |
| T-091 | Página Admin — Lista y gestión de productos | Frontend | ⏳ |
| T-092 | Formulario de creación/edición de producto | Frontend | ⏳ |
| T-093 | Indicador visual de stock bajo | Frontend | ⏳ |
| T-094 | Página Admin — Gestión de Pedidos | Frontend | ⏳ |
| T-095 | Cambio de estado de pedido desde panel admin | Frontend | ⏳ |
| T-096 | Página Admin — Dashboard con estadísticas | Frontend | ⏳ |
| T-097 | Gráfica de ventas por período (Recharts) | Frontend | ⏳ |
 
### 🧪 Pruebas Sprint 3 — Día 12-14
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-098 | Prueba del flujo completo de compra con PSE | BD/QA | ⏳ |
| T-099 | Prueba de cambio de estados de pedido | BD/QA | ⏳ |
| T-100 | Prueba de envío de notificaciones | BD/QA | ⏳ |
| T-101 | Pruebas de seguridad: rutas protegidas, roles | BD/QA | ⏳ |
| T-102 | Pruebas de responsividad en todas las pantallas nuevas | BD/QA | ⏳ |
| T-103 | Corrección de bugs y ajustes finales | Todo el equipo | ⏳ |
 
---
 
## Esquema de Base de Datos — Sprint 3
 
```sql
CREATE TABLE pedidos (
  id INT PRIMARY KEY AUTO_INCREMENT,
  numero_pedido VARCHAR(20) UNIQUE NOT NULL,
  usuario_id INT NOT NULL,
  estado ENUM('pendiente','en_preparacion','enviado','en_camino','entregado') DEFAULT 'pendiente',
  numero_guia VARCHAR(50),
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
 
## Criterios de Aceptación del Sprint 3
 
1. ✅ El carrito sidebar funciona y persiste entre sesiones.
2. ✅ Un cliente puede completar el checkout y pagar con PSE.
3. ✅ El sistema muestra el resultado del pago (exitoso / pendiente / rechazado).
4. ✅ El cliente puede rastrear su pedido con línea de tiempo de estados.
5. ✅ Se envía correo de notificación al confirmar la compra y al cambiar el estado.
6. ✅ El admin puede gestionar productos, pedidos y ver estadísticas.
7. ✅ El flujo completo (registro → compra → seguimiento) funciona sin errores.
8. ✅ Todas las vistas son responsivas en móvil, tablet y desktop.
---
 
## Distribución de Trabajo — Sprint 3
 
| Integrante | Tareas |
|-----------|--------|
| **Product Owner** | Validación de criterios de aceptación, comunicación con cliente |
| **Líder / Fullstack** | T-060, T-063, T-064, T-065, T-078, T-079 |
| **Frontend Dev** | T-055–T-059, T-066, T-068, T-073–T-074, T-083–T-084, T-091–T-097 |
| **Backend Dev** | T-067, T-070–T-072, T-075–T-077, T-080–T-082, T-085–T-090 |
| **BD / QA** | T-061–T-062, T-069, T-098–T-103 |
 
---
 
---
 
# 📊 Resumen General
 
## Cronograma Visual (Gantt Simplificado)
 
```
SPRINT 1 (Semanas 1-2) — Análisis y Diseño
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Días:          1  2  3  4  5  6  7  8  9  10 11 12 13 14
Entrevista    [██]
Requerimientos   [████████]
User Flow           [████]
Mockups Figma          [████████]
Diagramas UML             [████████]
Config. Repo               [████]
Wiki                          [████████████]
 
SPRINT 2 (Semanas 3-4) — Autenticación y Catálogo
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Días:          1  2  3  4  5  6  7  8  9  10 11 12 13 14
Config. BD    [████]
Auth Backend      [████████████]
Auth Frontend        [████████████]
Catálogo BE                  [████████]
Catálogo FE                     [████████]
Pruebas                                  [████████]
 
SPRINT 3 (Semanas 5-6) — Carrito, Compras y Admin
━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━━
Días:          1  2  3  4  5  6  7  8  9  10 11 12 13 14
Carrito FE    [████████]
Pedidos BE        [████████]
Checkout FE          [████████]
PSE                  [████████]
Trazabilidad              [████████]
Notificaciones                [████████]
Perfil/Hist.                     [████]
Admin Panel              [████████████]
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