#  Planificación de Sprints — Strooke
 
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
 
#  SPRINT 1 — Análisis y Diseño del Sistema
 
** Período:** Semanas 1 y 2
** Objetivo:** Documentar, analizar y diseñar el sistema completo antes de comenzar el desarrollo. Este sprint corresponde al **Avance 1** del curso.
 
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
 
1.  El acta de reunión con el cliente está firmada y subida al repositorio.
2.  Las 18 historias de usuario tienen criterios de aceptación definidos.
3.  Los diagramas UML (casos de uso, clases y secuencia) están completos.
4.  Los mockups de las 9 pantallas están diseñados en Figma.
5.  El User Flow cubre los 4 flujos principales del sistema.
6.  La Wiki tiene todas las páginas documentadas con sus enlaces.
7.  El repositorio tiene la estructura de carpetas correcta.
8.  El entorno de desarrollo (React + Node.js) está configurado y funcionando.
---
 
---
 
#  SPRINT 2 — Autenticación y Catálogo
 
** Período:** Semanas 3 y 4
** Objetivo:** Configurar la base de datos, implementar el sistema de autenticación completo (incluyendo Google OAuth) y desarrollar el catálogo de productos con filtros, búsqueda y detalle.
 
---
 
## Historias de Usuario Incluidas en Sprint 2
 
| ID | Historia | Responsable | Puntos | Prioridad | Estado |
|----|----------|-------------|--------|-----------|--------|
| HU-01 | Registro de usuario | Backend + Frontend | 5 | Alta | ✅ |
| HU-02 | Inicio de sesión | Backend + Frontend | 5 | Alta | ✅ |
| HU-03 | Recuperación de contraseña | Backend | 3 | Alta | ✅ |
| HU-06 | Ver catálogo de productos | Frontend | 5 | Alta | ✅ |
| HU-07 | Filtrar por categoría | Frontend | 3 | Alta | ✅ |
| HU-08 | Búsqueda de productos | Frontend | 3 | Alta | ✅ |
| HU-09 | Detalle completo de producto | Frontend | 3 | Alta | ✅ |
 
**Total de puntos del Sprint 2: 27 puntos**
 
---
 
## Tareas Técnicas del Sprint 2
 
### 🔧 Configuración Inicial — Día 1-2
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-029 | Crear base de datos MySQL (strooke_db) | BD/QA | ✅ |
| T-030 | Configurar Sequelize y conexión a MySQL | BD/QA | ✅ |
| T-031 | Configurar variables de entorno (.env) | Backend | ✅ |
| T-032 | Configurar Branch Protection Rules en GitHub | Líder | ✅ |
 
###  Autenticación (HU-01, HU-02, HU-03) — Día 2-8
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-033 | Crear modelo `Usuario` en Sequelize | BD/QA | ✅ |
| T-034 | Endpoint POST `/api/auth/register` con bcrypt | Backend | ✅ |
| T-035 | Endpoint POST `/api/auth/login` con JWT | Backend | ✅ |
| T-036 | Endpoint POST `/api/auth/forgot-password` con Nodemailer | Backend | ✅ |
| T-037 | Middleware de autenticación JWT | Líder | ✅ |
| T-038 | Middleware de autorización por roles | Líder | ✅ |
| T-039 | Pantalla de Registro (formulario + validación) | Frontend | ✅ |
| T-040 | Pantalla de Login (formulario + manejo de token) | Frontend | ✅ |
| T-041 | Pantalla de Recuperación de contraseña | Frontend | ✅ |
| T-042 | AuthContext en React | Frontend | ✅ |
| T-043 | Rutas protegidas (PrivateRoute) | Frontend | ✅ |
| T-044 | Login con Google OAuth 2.0 | Backend + Frontend | ✅ |
 
###  Catálogo de Productos (HU-06, HU-07, HU-08, HU-09) — Día 6-12
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-045 | Crear modelo `Producto` en Sequelize | BD/QA | ✅ |
| T-046 | Crear modelo `Categoria` en Sequelize | BD/QA | ✅ |
| T-047 | Seeder con datos de prueba (14 gorras) | BD/QA | ✅ |
| T-048 | Endpoint GET `/api/productos` con filtros y búsqueda | Backend | ✅ |
| T-049 | Endpoint GET `/api/productos/:id` (detalle) | Backend | ✅ |
| T-050 | Endpoint GET `/api/categorias` | Backend | ✅ |
| T-051 | Landing page | Frontend | ✅ |
| T-052 | Página de Catálogo con grid de productos | Frontend | ✅ |
| T-053 | Componente de filtros y búsqueda | Frontend | ✅ |
| T-054 | Página de Detalle de Producto con galería | Frontend | ✅ |
| T-055 | Navbar responsivo con contador de carrito | Frontend | ✅ |
 
###  Pruebas Sprint 2 — Día 12-14
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-055a | Pruebas funcionales de autenticación | BD/QA | ✅ |
| T-055b | Pruebas funcionales del catálogo y filtros | BD/QA | ✅ |
| T-055c | Pruebas de responsividad (móvil, tablet, desktop) | BD/QA | ✅ |
| T-055d | Corrección de bugs y ajustes finales | Todo el equipo | ✅ |
 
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
  login_intentos INT DEFAULT 0,
  bloqueado_hasta DATETIME,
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
 
1.  Un usuario puede registrarse y recibir confirmación.
2.  Un usuario puede iniciar sesión con correo/contraseña o con Google.
3.  El sistema bloquea la cuenta tras 5 intentos fallidos.
4.  Un usuario puede solicitar recuperación de contraseña.
5.  Las rutas protegidas bloquean el acceso a usuarios no autenticados.
6.  El catálogo muestra productos con imagen, nombre y precio.
7.  Se puede filtrar por categoría y buscar por nombre.
8.  El detalle del producto muestra galería, descripción y stock.
9.  El navbar es responsivo y funciona en móvil, tablet y desktop.
---
 
---
 
#  SPRINT 3 — Carrito, Compras, Envíos y Panel Admin
 
** Período:** Semanas 5 y 6
** Objetivo:** Implementar el flujo completo de compra con Wompi, trazabilidad de envíos, notificaciones automáticas, perfil de usuario, panel administrativo y despliegue en producción.
 
---
 
## Historias de Usuario Incluidas en Sprint 3
 
| ID | Historia | Responsable | Puntos | Prioridad | Estado |
|----|----------|-------------|--------|-----------|--------|
| HU-04 | Editar perfil de usuario | Frontend + Backend | 3 | Media | ✅ |
| HU-05 | Historial de compras | Frontend + Backend | 5 | Media | ✅ |
| HU-10 | Carrito de compras (sidebar) | Frontend + Backend | 8 | Alta | ✅ |
| HU-11 | Proceso de checkout | Frontend + Backend | 8 | Alta | ✅ |
| HU-12 | Pago con Wompi (PSE, Nequi, Tarjeta) | Frontend + Backend | 5 | Alta | ✅ |
| HU-13 | Rastrear estado del pedido | Frontend + Backend | 8 | Alta | ✅ |
| HU-14 | Notificaciones automáticas | Backend | 5 | Media | ✅ |
| HU-15 | Gestionar productos (Admin) | Backend + BD | 8 | Alta | ✅ |
| HU-16 | Gestionar pedidos (Admin) | Frontend + Backend | 5 | Alta | ✅ |
| HU-17 | Estadísticas de ventas (Admin) | Frontend + BD | 5 | Media | ✅ |
| HU-18 | Controlar stock | BD + Backend | 3 | Alta | ✅ |
 
**Total de puntos del Sprint 3: 63 puntos**
 
---
 
## Tareas Técnicas del Sprint 3
 
### 🛒 Carrito y Compra (HU-10, HU-11, HU-12) — Día 1-7
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-056 | CartContext en React | Frontend | ✅ |
| T-057 | Sidebar de carrito deslizante | Frontend | ✅ |
| T-058 | Lógica: agregar, quitar, modificar cantidad | Frontend | ✅ |
| T-059 | Cálculo automático de subtotal y total | Frontend | ✅ |
| T-060 | Persistencia del carrito (localStorage) | Frontend | ✅ |
| T-061 | Validación de stock al agregar al carrito | Frontend + Líder | ✅ |
| T-062 | Crear modelo `Pedido` en Sequelize | BD/QA | ✅ |
| T-063 | Crear modelo `DetallePedido` en Sequelize | BD/QA | ✅ |
| T-064 | Endpoint POST `/api/pedidos` con transacción Sequelize | Líder | ✅ |
| T-065 | Generación de número de pedido único (ORD-YYYYMMDD-XXXX) | Líder | ✅ |
| T-066 | Reducción automática de stock al confirmar pedido | Líder | ✅ |
| T-067 | Página de Checkout (dirección + Wompi) | Frontend | ✅ |
| T-068 | Integración con Wompi (PSE, Nequi, Tarjeta — sandbox) | Backend | ✅ |
| T-069 | Pantalla de resultado de pago (3 estados) | Frontend | ✅ |
 
###  Trazabilidad de Envíos (HU-13) — Día 5-10
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-070 | Crear modelo `HistorialEnvio` en Sequelize | BD/QA | ✅ |
| T-071 | Endpoint GET `/api/pedidos/:numero_pedido/estado` | Backend | ✅ |
| T-072 | Generación de número de guía simulado (STR-YYYYMMDD-XXXX) | Backend | ✅ |
| T-073 | Endpoint PATCH `/api/pedidos/admin/:id/estado` | Backend | ✅ |
| T-074 | Componente Timeline de estados del pedido | Frontend | ✅ |
| T-075 | Página de Seguimiento de Pedido | Frontend | ✅ |
 
###  Notificaciones (HU-14) — Día 5-10
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-076 | Servicio de correo con Resend (producción) | Backend | ✅ |
| T-077 | Plantilla HTML: confirmación de compra | Backend | ✅ |
| T-078 | Plantilla HTML: cambio de estado del pedido | Backend | ✅ |
| T-079 | Trigger de correo al confirmar pedido | Líder | ✅ |
| T-080 | Trigger de correo al actualizar estado (admin) | Líder | ✅ |
 
###  Perfil e Historial (HU-04, HU-05) — Día 7-11
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-081 | Endpoint GET `/api/usuarios/perfil` | Backend | ✅ |
| T-082 | Endpoint PUT `/api/usuarios/perfil` | Backend | ✅ |
| T-083 | Endpoint GET `/api/pedidos/mis-pedidos` | Backend | ✅ |
| T-084 | Página de Perfil de Usuario (edición + historial) | Frontend | ✅ |
| T-085 | Historial de compras integrado en Perfil | Frontend | ✅ |
 
###  Panel Admin (HU-15, HU-16, HU-17, HU-18) — Día 6-12
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-086 | Endpoint POST `/api/admin/productos` (crear) | Backend | ✅ |
| T-087 | Endpoint PUT `/api/admin/productos/:id` (editar) | Backend | ✅ |
| T-088 | Endpoint DELETE `/api/admin/productos/:id` (soft delete) | Backend | ✅ |
| T-089 | Endpoint PATCH `/api/admin/productos/:id/stock` | Backend | ✅ |
| T-090 | Endpoint GET `/api/admin/pedidos` (con filtros) | Backend | ✅ |
| T-091 | Endpoint GET `/api/admin/estadisticas` | Backend | ✅ |
| T-092 | AdminLayout con sidebar y navegación | Frontend | ✅ |
| T-093 | Página Admin — Lista y gestión de productos | Frontend | ✅ |
| T-094 | Indicador visual de stock bajo | Frontend | ✅ |
| T-095 | Página Admin — Gestión de Pedidos | Frontend | ✅ |
| T-096 | Cambio de estado de pedido desde panel admin | Frontend | ✅ |
| T-097 | Dashboard con estadísticas | Frontend | ✅ |
| T-098 | Gráfica de ventas por período (Recharts) | Frontend | ✅ |
 
###  Despliegue en Producción — Día 10-12
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-099 | Despliegue del backend en Railway | Líder | ✅ |
| T-100 | Configuración de MySQL en Railway | BD/QA | ✅ |
| T-101 | Despliegue del frontend en Vercel | Líder | ✅ |
| T-102 | Configuración de variables de entorno en producción | Líder | ✅ |
| T-103 | Seeder en base de datos de producción | BD/QA | ✅ |
| T-104 | Configuración de Wompi con URL de producción | Backend | ✅ |
| T-105 | Configuración de Resend para correos en producción | Backend | ✅ |
| T-106 | Configuración de Google OAuth con dominio de producción | Líder | ✅ |
 
###  Pruebas Sprint 3 — Día 12-14
 
| # | Tarea | Responsable | Estado |
|---|-------|-------------|--------|
| T-107 | Prueba del flujo completo de compra con Wompi | BD/QA | ⏳ |
| T-108 | Prueba de cambio de estados de pedido | BD/QA | ⏳ |
| T-109 | Prueba de envío de notificaciones | BD/QA | ⏳ |
| T-110 | Pruebas de seguridad: rutas protegidas, roles | BD/QA | ⏳ |
| T-111 | Pruebas de responsividad en todas las pantallas | BD/QA | ⏳ |
| T-112 | Corrección de bugs y ajustes finales | Todo el equipo | ⏳ |
 
---
 
## Esquema de Base de Datos — Sprint 3
 
```sql
CREATE TABLE pedidos (
  id INT PRIMARY KEY AUTO_INCREMENT,
  numero_pedido VARCHAR(20) UNIQUE NOT NULL,
  usuario_id INT NOT NULL,
  estado ENUM('pendiente','en_preparacion','enviado','en_camino','entregado','cancelado') DEFAULT 'pendiente',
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
 
1.  El carrito sidebar funciona y persiste entre sesiones.
2.  Un cliente puede completar el checkout y pagar con Wompi (PSE, Nequi, Tarjeta).
3.  El sistema muestra el resultado del pago (exitoso / pendiente / rechazado).
4.  El cliente puede rastrear su pedido con línea de tiempo de estados.
5.  Se envía correo de notificación al confirmar la compra y al cambiar el estado.
6.  El admin puede gestionar productos, pedidos y ver estadísticas con gráficas.
7.  El flujo completo (registro → compra → seguimiento) funciona sin errores en producción.
8.  Todas las vistas son responsivas en móvil, tablet y desktop.
9.  El sistema está desplegado y accesible en https://strooke.vercel.app
---
 
## Distribución de Trabajo — Sprint 3
 
| Integrante | Tareas |
|-----------|--------|
| **Product Owner** | Validación de criterios de aceptación, comunicación con cliente |
| **Líder / Fullstack** | T-061, T-064–T-066, T-079–T-080, T-099, T-101–T-102, T-106 |
| **Frontend Dev** | T-056–T-060, T-067, T-069, T-074–T-075, T-084–T-085, T-092–T-098 |
| **Backend Dev** | T-068, T-071–T-073, T-076–T-078, T-081–T-083, T-086–T-091, T-104–T-105 |
| **BD / QA** | T-062–T-063, T-070, T-100, T-103, T-107–T-112 |
 
---
 
---
 
 
## Definición de Hecho (Definition of Done)
 
Una historia de usuario se considera **Terminada** cuando:
 
- [x] El código está en la rama correspondiente y el PR fue aprobado.
- [x] La funcionalidad fue probada manualmente por QA.
- [x] La pantalla funciona en móvil, tablet y desktop.
- [x] No hay errores en consola del navegador.
- [x] El código tiene comentarios en funciones complejas.
- [x] La Wiki fue actualizada si hubo cambios en el diseño.
- [x] La funcionalidad está desplegada y verificada en producción.