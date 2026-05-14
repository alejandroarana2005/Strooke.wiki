# ⚙️ Stack Tecnológico
 
## Tecnologías Seleccionadas y Justificación
 
| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| **Frontend** | React 19 + Vite 8 | Ecosistema amplio, ideal para SPAs con estado complejo. Vite acelera el desarrollo con HMR instantáneo. |
| **Estilos** | Tailwind CSS 3 | Diseño responsivo rápido sin CSS desde cero. Consistencia visual en equipo pequeño. |
| **Backend** | Node.js v24 + Express 5 | Ligero, mismo lenguaje JS que el frontend, perfecto para APIs REST. |
| **Base de Datos** | MySQL 8.4 | Familiar en entornos académicos, ideal para datos relacionales. |
| **ORM** | Sequelize 6 | Abstrae SQL, protege contra inyección, facilita migraciones con `sync()`. |
| **Autenticación** | JWT + bcrypt | Estándar de industria para sesiones sin estado y hashing de contraseñas. |
| **OAuth** | Google OAuth 2.0 + @react-oauth/google | Login social sin contraseña, mejora la experiencia de usuario. |
| **Pasarela de Pagos** | Wompi | Pasarela colombiana con soporte PSE, Nequi y tarjetas. Sandbox gratuito, sin requerir empresa constituida. |
| **Correos** | Resend | API de email confiable en Railway. Plan gratuito con 3000 emails/mes. |
| **Control de versiones** | GitHub + Git Flow | Trabajo colaborativo con ramas por feature, PRs para revisión. |
| **Diseño UI** | Figma | Gratuito, colaborativo en tiempo real, ideal para mockups. |
| **Deploy Frontend** | Vercel | Gratuito, CI/CD automático desde GitHub, ideal para React. |
| **Deploy Backend** | Railway | Soporte nativo para Node.js y MySQL addon. CI/CD automático. |
 
---
 
## Arquitectura del Sistema
 
```
┌─────────────────────────────────────────────┐
│              CLIENTE (Vercel)                │
│         React 19 + Vite + Tailwind          │
│         https://strooke.vercel.app          │
└──────────────────┬──────────────────────────┘
                   │ HTTP / REST API
                   │ JWT en headers
┌──────────────────▼──────────────────────────┐
│             SERVIDOR (Railway)               │
│         Node.js v24 + Express 5             │
│   https://strooke-production.up.railway.app │
└──────────────────┬──────────────────────────┘
                   │ Sequelize ORM
┌──────────────────▼──────────────────────────┐
│           BASE DE DATOS (Railway)            │
│              MySQL 8.4.8                    │
└──────────────────────────────────────────────┘
 
Servicios externos:
├── Google OAuth 2.0 → Autenticación social
├── Wompi → Pasarela de pagos (PSE, Nequi, Tarjeta)
└── Resend → Envío de correos transaccionales
```
 
---
 
## Dependencias del Backend
 
| Paquete | Versión | Propósito |
|---------|---------|-----------|
| express | ^5.2.1 | Framework web API REST |
| sequelize | ^6.37.8 | ORM para MySQL |
| mysql2 | ^3.19.1 | Driver MySQL para Node.js |
| bcrypt | ^6.0.0 | Hash seguro de contraseñas |
| jsonwebtoken | ^9.0.3 | Generación y verificación JWT |
| dotenv | ^17.3.1 | Variables de entorno |
| cors | ^2.8.6 | Middleware CORS |
| nodemailer | ^8.0.2 | Envío de correos (desarrollo) |
| resend | latest | Envío de correos (producción) |
| google-auth-library | latest | Verificación tokens Google OAuth |
| nodemon | ^3.1.14 | Recarga automática en desarrollo |
 
## Dependencias del Frontend
 
| Paquete | Versión | Propósito |
|---------|---------|-----------|
| react | ^19.2.4 | Librería principal de UI |
| react-dom | ^19.2.4 | Renderizado React en el DOM |
| react-router-dom | ^7.14.1 | Enrutamiento del lado del cliente |
| axios | ^1.15.0 | Cliente HTTP para la API |
| lucide-react | ^1.8.0 | Íconos SVG |
| @react-oauth/google | latest | Botón de login con Google |
| vite | ^8.0.0 | Bundler y servidor de desarrollo |
| tailwindcss | ^3.4.19 | Framework CSS utilitario |
 
---
 
## Estructura del Repositorio
 
```
Strooke/
├── client/                  # Frontend React
│   ├── src/
│   │   ├── components/      # Componentes reutilizables
│   │   │   ├── layout/      # Navbar, Footer
│   │   │   └── ui/          # Botones, Cards, GoogleAuthButton
│   │   ├── pages/           # Páginas principales
│   │   │   └── admin/       # Panel administrativo
│   │   ├── context/         # AuthContext, CartContext
│   │   ├── services/        # api.js (axios)
│   │   ├── hooks/           # Custom hooks
│   │   └── utils/           # Funciones helper
│   ├── public/
│   ├── vercel.json          # Configuración SPA routing
│   └── index.html           # Script de Wompi widget
│
├── server/                  # Backend Node.js
│   ├── controllers/         # Lógica de negocio
│   ├── models/              # Modelos Sequelize
│   ├── routes/              # Rutas de la API
│   ├── middleware/          # authMiddleware, roleMiddleware
│   ├── services/            # emailService.js (Resend)
│   ├── config/              # database.js
│   ├── seeders/             # seed.js, seed-prod.js
│   └── index.js             # Punto de entrada
│
├── docs/                    # PDFs, diagramas, actas
├── .gitignore
└── README.md
```
 
---
 
## Variables de Entorno
 
### Backend (`server/.env`)
```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_NAME=strooke_db
DB_USER=root
DB_PASSWORD=
JWT_SECRET=
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
GOOGLE_CLIENT_ID=
GOOGLE_CLIENT_SECRET=
EMAIL_USER=
EMAIL_PASS=
RESEND_API_KEY=
WOMPI_PUBLIC_KEY=
WOMPI_PRIVATE_KEY=
WOMPI_INTEGRITY_SECRET=
WOMPI_EVENTS_SECRET=
```
 
### Frontend (`client/.env`)
```env
VITE_API_URL=http://localhost:3001/api
VITE_GOOGLE_CLIENT_ID=
VITE_WOMPI_PUBLIC_KEY=
```