#  Guía de Instalación Local
 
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
git clone https://github.com/alejandroarana2005/Strooke.git
cd Strooke
```
 
---
 
## Paso 2 — Configurar la Base de Datos
 
1. Abre tu cliente MySQL (MySQL Workbench, DBeaver o terminal).
2. Crea la base de datos:
```sql
CREATE DATABASE strooke_db CHARACTER SET utf8mb4 COLLATE utf8mb4_unicode_ci;
```
 
---
 
## Paso 3 — Configurar el Backend
 
```bash
cd server
npm install
```
 
Crea el archivo de variables de entorno manualmente:
 
```bash
touch .env
```
 
Edita el archivo `server/.env` con tus credenciales:
 
```env
PORT=3001
DB_HOST=localhost
DB_PORT=3306
DB_NAME=strooke_db
DB_USER=root
DB_PASSWORD=tu_password_mysql
JWT_SECRET=strooke_secret_key_muy_larga_2024
NODE_ENV=development
FRONTEND_URL=http://localhost:5173
 
# Google OAuth
GOOGLE_CLIENT_ID=tu_google_client_id
GOOGLE_CLIENT_SECRET=tu_google_client_secret
 
# Nodemailer (correos en desarrollo)
EMAIL_USER=tu_correo@gmail.com
EMAIL_PASS=tu_app_password_gmail
 
# Resend (correos en producción)
RESEND_API_KEY=re_xxxxxxxxxxxxxxxx
 
# Wompi (pasarela de pagos)
WOMPI_PUBLIC_KEY=pub_test_xxxxxxxxxxxxxxxx
WOMPI_PRIVATE_KEY=prv_test_xxxxxxxxxxxxxxxx
WOMPI_INTEGRITY_SECRET=test_integrity_xxxxxxxxxxxxxxxx
WOMPI_EVENTS_SECRET=test_events_xxxxxxxxxxxxxxxx
```
 
> ⚠️ Las tablas se crean automáticamente al iniciar el servidor gracias a `sync()` de Sequelize. No es necesario ejecutar migraciones manualmente.
 
```bash
npm run dev
```
 
> El servidor estará disponible en: `http://localhost:3001`
 
---
 
## Paso 4 — Configurar el Frontend
 
```bash
cd ../client
npm install
touch .env
```
 
Edita el archivo `client/.env`:
 
```env
VITE_API_URL=http://localhost:3001/api
VITE_GOOGLE_CLIENT_ID=tu_google_client_id
VITE_WOMPI_PUBLIC_KEY=pub_test_xxxxxxxxxxxxxxxx
```
 
```bash
npm run dev
```
 
> La aplicación estará disponible en: `http://localhost:5173`
 
---
 
## Paso 5 — Cargar Datos de Prueba (Opcional)
 
```bash
cd server
npm run seed
```
 
Esto carga 14 gorras y 3 categorías en la base de datos local.
 
---
 
## Paso 6 — Crear Usuario Administrador
 
Para acceder al panel admin, ejecuta en MySQL:
 
```sql
UPDATE usuarios SET rol = 'admin' WHERE correo = 'tu_correo@gmail.com';
```
 
---
 
## Paso 7 — Verificar Instalación
 
Abre `http://localhost:5173` — deberías ver la landing page de Strooke.
 
Para verificar el backend: `http://localhost:3001/api/productos`
 
---
 
## Scripts Disponibles
 
### Backend (`/server`)
 
| Script | Descripción |
|--------|-------------|
| `npm run dev` | Inicia el servidor con nodemon (recarga automática) |
| `npm run start` | Inicia el servidor en modo producción |
| `npm run seed` | Carga los datos de prueba locales |
 
### Frontend (`/client`)
 
| Script | Descripción |
|--------|-------------|
| `npm run dev` | Inicia el servidor de desarrollo con Vite |
| `npm run build` | Genera el build de producción |
| `npm run preview` | Previsualiza el build de producción |
 
---
 
## URLs de Producción
 
| Servicio | URL |
|---------|-----|
| Frontend | https://strooke.vercel.app |
| Backend | https://strooke-production.up.railway.app |
 
---
 
## Solución de Problemas Comunes
 
**Error: `Cannot connect to MySQL`**
- Verifica que MySQL esté corriendo: `sudo service mysql start`
- Confirma las credenciales en el archivo `.env`
**Error: `Port 3001 already in use`**
- Cambia el `PORT` en el `.env` del backend a `3002` o cualquier puerto libre.
**Error: `CORS blocked`**
- Asegúrate de que `FRONTEND_URL` en el `.env` del backend sea `http://localhost:5173`.
**Google OAuth no funciona**
- Verifica que `http://localhost:5173` esté en los Authorized JavaScript origins en Google Cloud Console.
**Wompi no abre el widget**
- Verifica que `VITE_WOMPI_PUBLIC_KEY` esté correctamente configurada en `client/.env`.
- Asegúrate de que el script de Wompi esté en `client/index.html`.
**Los correos no llegan**
- En desarrollo: verifica `EMAIL_USER` y `EMAIL_PASS` (App Password de Gmail).
- En producción: verifica `RESEND_API_KEY` en Railway.