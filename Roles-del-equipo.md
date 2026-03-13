# 👥 Roles del Equipo

## Estructura del Equipo (4 personas)

| Rol | Integrante | GitHub | Responsabilidades Principales |
|-----|-----------|--------|-------------------------------|
| **Líder de Proyecto / Scrum-Master** | Alejandro Arana Fernandez | @alejandroarana2005 | Coordinación del equipo, integración frontend-backend, revisión de PRs, documentación general, resolución de conflictos técnicos |
| **Frontend Developer / Product Owner** | Juan Miguel Robayo Diaz | @Juanmird-22 | Desarrollo de interfaces con React + Tailwind, responsividad, experiencia de usuario , documentación general , representar la visión del cliente, validar que el producto cumpla los objetivos de negocio |
| **Backend Developer** | Jhoan Ortiz Parra | @jhoanortiz-rgb | API REST con Express, autenticación JWT, lógica de negocio, notificaciones con Nodemailer |
| **BD + QA** | Sergio Andrés Martínez Aroca | @sergiomartinez77 | Diseño del esquema MySQL, migraciones con Sequelize, seeders de datos de prueba, pruebas funcionales |

---

## Responsabilidades Detalladas

### 🎯 Product Owner 

**Visión del producto:**

-Representar los intereses del cliente y los usuarios finales en cada decisión del proyecto.
-Definir y comunicar claramente la visión del producto al equipo.
-Asegurarse de que el sistema resuelva el problema real del negocio.
-Validar que las funcionalidades entregadas cumplan con los objetivos planteados.

**Gestión del backlog:**

-Crear, mantener y priorizar el backlog de historias de usuario.
-Definir los criterios de aceptación de cada historia de usuario junto con el equipo.
-Aprobar o rechazar las historias de usuario completadas al final de cada sprint.
-Ajustar prioridades del backlog según el avance y los imprevistos del proyecto.

**Comunicación y validación:**

-Ser el punto de contacto principal con el cliente (docente / usuario simulado).
-Gestionar y documentar las actas de reunión con el cliente.
-Asegurarse de que los requerimientos estén claros antes de iniciar cada sprint.
-Presentar el avance del producto al cliente al cierre de cada sprint (Sprint Review).

---

### 🏆 Líder de Proyecto / Fullstack

**Gestión del proyecto:**
- Coordinar reuniones del equipo (semanales y daily asíncronos).
- Gestionar el tablero de GitHub Projects.
- Asegurarse de que los sprints avancen según lo planeado.
- Comunicación con el docente / cliente.

**Técnico:**
- Revisar y aprobar Pull Requests.
- Resolver conflictos de merge.
- Implementar middleware de autenticación y autorización.
- Apoyar a los demás integrantes cuando tengan bloqueos.
- Configurar el entorno de despliegue (Railway + Vercel).

---

### 🎨 Frontend Developer

**Responsabilidades:**
- Configurar React + Vite + Tailwind CSS.
- Crear y mantener los componentes reutilizables (Navbar, Footer, Cards, etc.).
- Implementar el sistema de rutas con React Router.
- Desarrollar los Context (AuthContext, CartContext).
- Asegurar que todas las pantallas sean responsivas.
- Consumir los endpoints de la API usando Axios o Fetch.
- Implementar manejo de errores y estados de carga en la UI.

**Pantallas a cargo:**
- Landing page, Catálogo, Detalle de producto
- Login, Registro, Recuperación de contraseña
- Carrito, Checkout, Confirmación de compra
- Perfil, Historial de compras, Seguimiento de pedido
- Panel admin (vistas)

---

### ⚙️ Backend Developer

**Responsabilidades:**
- Configurar Node.js + Express con estructura MVC.
- Diseñar e implementar todos los endpoints REST.
- Implementar autenticación con JWT y bcrypt.
- Implementar la lógica de negocio (pedidos, stock, guías).
- Configurar Nodemailer para notificaciones simuladas.
- Escribir middleware de validación de datos (express-validator).
- Documentar los endpoints en el README o Wiki.

**Endpoints a cargo:**
- `/api/auth` — Registro, login, recuperación de contraseña
- `/api/productos` — CRUD de productos con filtros
- `/api/pedidos` — Creación y consulta de pedidos
- `/api/admin` — Gestión administrativa
- `/api/usuarios` — Perfil y datos del usuario

---

### 🗄️ Base de Datos + QA

**Base de Datos:**
- Diseñar el modelo entidad-relación.
- Crear y mantener los modelos Sequelize.
- Crear y ejecutar migraciones de base de datos.
- Crear seeders con datos de prueba realistas.
- Optimizar consultas cuando sea necesario.
- Documentar el esquema de base de datos en la Wiki.

**QA (Calidad):**
- Ejecutar pruebas funcionales de cada Historia de Usuario.
- Verificar el correcto funcionamiento en los 3 breakpoints (móvil, tablet, desktop).
- Reportar bugs con descripción clara en GitHub Issues.
- Verificar que los criterios de aceptación de cada HU se cumplen.
- Documentar los resultados de las pruebas.

---

## Herramientas de Comunicación

| Herramienta | Uso |
|-------------|-----|
| **GitHub Projects** | Gestión de tareas y seguimiento de sprints |
| **GitHub Issues** | Reporte de bugs y tareas técnicas |
| **Pull Requests** | Revisión de código entre pares |
| **WhatsApp / Discord** | Comunicación rápida del equipo |
| **Google Meet / Zoom** | Reuniones semanales de revisión |

---

## Acuerdos del Equipo

1. Todos los cambios deben ir a través de Pull Requests (no push directo a `main` ni `develop`).
2. Cada PR necesita al menos 1 aprobación antes del merge.
3. Los commits deben seguir la convención establecida (ver [Convenciones de Git](./Convenciones-Git)).
4. Si alguien está bloqueado más de 2 horas, debe notificar al equipo.
5. Las ramas deben eliminarse después del merge.
6. La Wiki se actualiza al final de cada sprint.
