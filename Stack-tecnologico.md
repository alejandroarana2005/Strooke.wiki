# ⚙️ Stack Tecnológico

## Tecnologías Seleccionadas y Justificación

| Capa | Tecnología | Justificación |
|------|-----------|---------------|
| **Frontend** | React + Vite | Ecosistema amplio, ideal para SPAs con estado complejo como carrito. Vite acelera el desarrollo con HMR instantáneo. |
| **Estilos** | Tailwind CSS | Diseño responsivo rápido sin CSS desde cero. Consistencia visual en equipo pequeño. |
| **Backend** | Node.js + Express | Ligero, mismo lenguaje JS que el frontend, gran comunidad, perfecto para APIs REST. |
| **Base de Datos** | MySQL | Familiar en entornos académicos, ideal para datos relacionales (pedidos, productos, usuarios). |
| **ORM** | Sequelize | Abstrae SQL, protege contra inyección, facilita migraciones y modelos. |
| **Autenticación** | JWT + bcrypt | Estándar de industria: JWT para sesiones sin estado, bcrypt para hashing de contraseñas. |
| **Notificaciones** | Nodemailer | Simula envío de correos sin costo adicional, fácil de configurar. |
| **Control de versiones** | GitHub + Git Flow | Trabajo colaborativo con ramas por feature, PRs para revisión entre compañeros. |
| **Diseño UI** | Figma | Gratuito, colaborativo en tiempo real, ideal para mockups del equipo. |
| **Deploy Frontend** | Vercel | Gratuito, CI/CD automático desde GitHub, ideal para React. |
| **Deploy Backend** | Railway | Gratuito en tier académico, soporte nativo para Node.js y MySQL. |

---

## Arquitectura del Sistema

```
┌─────────────────────────────────────────────┐
│                  CLIENTE                     │
│         React + Vite + Tailwind CSS         │
│              (Vercel)                        │
└──────────────────┬──────────────────────────┘
                   │ HTTP / REST API
                   │ JWT en headers
┌──────────────────▼──────────────────────────┐
│                  SERVIDOR                    │
│            Node.js + Express                │
│         Middleware Auth (JWT)               │
│              (Railway)                       │
└──────────────────┬──────────────────────────┘
                   │ Sequelize ORM
┌──────────────────▼──────────────────────────┐
│              BASE DE DATOS                   │
│                 MySQL                        │
│              (Railway)                       │
└─────────────────────────────────────────────┘
```

---

## Estructura del Repositorio

```
capstore/
├── client/                  # Frontend React
│   ├── src/
│   │   ├── components/      # Componentes reutilizables
│   │   ├── pages/           # Páginas principales
│   │   ├── hooks/           # Custom hooks
│   │   ├── context/         # Context API (carrito, auth)
│   │   ├── services/        # Llamadas a la API
│   │   └── utils/           # Funciones helper
│   ├── public/
│   └── package.json
│
├── server/                  # Backend Node.js
│   ├── controllers/         # Lógica de negocio
│   ├── models/              # Modelos Sequelize
│   ├── routes/              # Definición de rutas
│   ├── middleware/          # Auth, validación, errores
│   ├── config/              # Configuración DB, JWT
│   └── package.json
│
├── docs/                    # Documentación adicional
│   ├── diagrams/            # UML exportados
│   └── mockups/             # Capturas de Figma
│
├── .github/
│   └── PULL_REQUEST_TEMPLATE.md
│
├── README.md
└── .gitignore
```

---

## Variables de Entorno

### Backend (`server/.env`)
```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_NAME=capstore_db
DB_USER=root
DB_PASSWORD=tu_password
JWT_SECRET=tu_clave_secreta_muy_larga
JWT_EXPIRES_IN=7d
EMAIL_USER=tu_correo@gmail.com
EMAIL_PASS=tu_app_password
NODE_ENV=development
```

### Frontend (`client/.env`)
```env
VITE_API_URL=http://localhost:3001/api
```
