# 🚀 Guía de Instalación Local

## Prerrequisitos

Asegúrate de tener instalado en tu máquina:

| Herramienta | Versión mínima | Verificar con |
|-------------|---------------|---------------|
| Node.js | v18.x o superior | `node -v` |
| npm | v9.x o superior | `npm -v` |
| MySQL | v8.x o superior | `mysql --version` |
| Git | Cualquier reciente | `git --version` |

---

## Paso 1 — Clonar el Repositorio

```bash
git clone https://github.com/tu-org/capstore.git
cd capstore
```

---

## Paso 2 — Configurar la Base de Datos

1. Abre tu cliente MySQL (MySQL Workbench, DBeaver o terminal).
2. Crea la base de datos:

```sql
CREATE DATABASE capstore_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```

---

## Paso 3 — Configurar el Backend

```bash
# Entrar a la carpeta del servidor
cd server

# Instalar dependencias
npm install

# Crear archivo de variables de entorno
cp .env.example .env
```

Edita el archivo `.env` con tus credenciales:

```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_NAME=capstore_db
DB_USER=root
DB_PASSWORD=tu_password_mysql
JWT_SECRET=capstore_secret_key_muy_larga_2024
JWT_EXPIRES_IN=7d
EMAIL_USER=tu_correo@gmail.com
EMAIL_PASS=tu_app_password_gmail
NODE_ENV=development
```

```bash
# Ejecutar migraciones (crea las tablas)
npm run migrate

# Cargar datos de prueba (seeders)
npm run seed

# Iniciar el servidor en modo desarrollo
npm run dev
```

> El servidor estará disponible en: `http://localhost:3001`

---

## Paso 4 — Configurar el Frontend

```bash
# Volver a la raíz y entrar al cliente
cd ../client

# Instalar dependencias
npm install

# Crear archivo de variables de entorno
cp .env.example .env
```

Edita el archivo `client/.env`:

```env
VITE_API_URL=http://localhost:3001/api
```

```bash
# Iniciar el servidor de desarrollo
npm run dev
```

> La aplicación estará disponible en: `http://localhost:5173`

---

## Paso 5 — Verificar Instalación

Abre tu navegador en `http://localhost:5173`. Deberías ver la landing page de CapStore.

Para verificar que el backend responde, visita:
`http://localhost:3001/api/productos` — debería retornar el JSON con los productos de prueba.

---

## Scripts Disponibles

### Backend (`/server`)

| Script | Descripción |
|--------|-------------|
| `npm run dev` | Inicia el servidor con nodemon (recarga automática) |
| `npm run start` | Inicia el servidor en modo producción |
| `npm run migrate` | Ejecuta las migraciones de la base de datos |
| `npm run seed` | Carga los datos de prueba |
| `npm run migrate:undo` | Revierte la última migración |

### Frontend (`/client`)

| Script | Descripción |
|--------|-------------|
| `npm run dev` | Inicia el servidor de desarrollo con Vite |
| `npm run build` | Genera el build de producción |
| `npm run preview` | Previsualiza el build de producción |

---

## Solución de Problemas Comunes

**Error: `Cannot connect to MySQL`**
- Verifica que MySQL esté corriendo: `sudo service mysql start`
- Confirma las credenciales en el archivo `.env`

**Error: `Port 3001 already in use`**
- Cambia el `PORT` en el `.env` del backend a `3002` o cualquier puerto libre.

**Error: `CORS blocked`**
- Asegúrate de que el backend tenga configurado CORS para `http://localhost:5173`.

**El correo no se envía (Nodemailer)**
- Verifica que el `EMAIL_USER` y `EMAIL_PASS` sean correctos.
- Para Gmail, usa una **App Password** (no tu contraseña normal): [Guía Google](https://support.google.com/accounts/answer/185833)
