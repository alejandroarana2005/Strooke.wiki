# 🧢 Strooke — Plataforma Web para Venta y Distribución de Gorras
 
---
 
## ¿Qué es Strooke?
 
**Strooke** es una plataforma de comercio electrónico orientada a la venta y distribución de gorras streetwear. El sistema es un e-commerce completo con gestión de usuarios, catálogo dinámico, carrito de compras, pasarela de pagos real con Wompi, trazabilidad de envíos y panel administrativo.
 
> **Problema que resuelve:** Las tiendas pequeñas de accesorios no cuentan con herramientas digitales propias para gestionar ventas, inventario y seguimiento de pedidos de manera centralizada. Strooke ofrece una solución web completa, accesible desde cualquier dispositivo.
 
---
 
##  URLs de Producción
 
| Servicio | URL |
|---------|-----|
| **Frontend** | https://strooke.vercel.app |
| **Backend** | https://strooke-production.up.railway.app |
| **API** | https://strooke-production.up.railway.app/api |
 
---
 
##  Índice de la Wiki
 
| Sección | Descripción |
|---------|-------------|
| [ Análisis de Requerimientos](./Analisis-de-Requerimientos) | Historias de usuario, RF y RNF |
| [ Actores y Roles del Sistema](./Actores-y-Roles) | Descripción de roles: Admin y Cliente |
| [ User Flow](./User-Flow) | Flujos de navegación del sistema |
| [ Mockups y Pantallas](./Mockups) | Descripción de pantallas principales |
| [ Diagramas UML](./Diagramas-UML) | Casos de uso, clases y secuencia |
| [ Stack Tecnológico](./Stack-Tecnologico) | Tecnologías y justificación |
| [ Roles del Equipo](./Roles-del-Equipo) | Integrantes y responsabilidades |
| [ Sprints y Planificación](./Planificacion-Sprints) | Sprint 1, 2 y 3 detallados |
| [ Gestión de Riesgos](./Gestion-de-Riesgos) | Matriz de riesgos del proyecto |
| [ Actas de Reunión](./Actas-de-Reunion) | Reuniones con cliente y equipo |
| [ Guía de Instalación](./Guia-de-Instalacion) | Cómo correr el proyecto localmente |
| [ Convenciones de Git](./Convenciones-Git) | Ramas, commits y PRs |
| [ GCS](./GCS-Strooke) | Versiones de dependencias y variables de entorno |
| [ Estimación de Costos](./Estimacion-Costos) | Cálculo de recursos financieros, materiales y de tiempo |
 
---
 
## 👥 Equipo de Desarrollo
 
| Nombre | Rol | GitHub |
|--------|-----|--------|
| ALEJANDRO ARANA FERNANDEZ — 2220232039 | Líder de Proyecto / Front-End | @alejandroarana2005 |
| JUAN MIGUEL ROBAYO DIAZ — 2220232004 | Product Owner | @Juanmird-22 |
| JHOAN ORTIZ PARRA | Backend Developer | @jhoanortiz-rgb |
| SERGIO ANDRES MARTINEZ | Base de Datos / QA | @sergiomartinez77 |
 
---
 
##  Estado del Proyecto
 
| Fase | Estado |
|------|--------|
| Sprint 1 — Análisis y Diseño |  Completado |
| Sprint 2 — Autenticación y Catálogo |  Completado |
| Sprint 3 — Carrito, Compras y Admin | Completado |
| Despliegue en producción |  Completado |
| Pruebas finales | 🔄 En progreso |
 
---
 
## 🛠️ Tecnologías utilizadas
 
```
Frontend   → React 19 + Vite + Tailwind CSS
Backend    → Node.js + Express
Base Datos → MySQL 8 + Sequelize ORM
Auth       → JWT + bcrypt + Google OAuth
Pagos      → Wompi (PSE, Nequi, Tarjeta)
Email      → Resend
Deploy     → Vercel (FE) + Railway (BE)
```