# Despliegue Rápido: Aiven + Render + Vercel

## 1. Aiven (Base de datos MySQL)
1. Crea un servicio **MySQL** en [Aiven](https://console.aiven.io/).
2. En **Overview**, copia:
   - **Host** → `DB_HOST`
   - **Port** → `DB_PORT`
   - **User** → `DB_USER` (`avnadmin`)
   - **Password** → `DB_PASSWORD`
   - **Database** → `DB_NAME` (`defaultdb`)

## 2. Render (Backend + `ms-pdf` + `ms-email`)
1. Sube los cambios a GitHub.
2. En [Render](https://dashboard.render.com/) haz clic en **New + → Blueprint** y elige este repositorio (`render.yaml`).
3. Completa las variables solicitadas:
   - `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` (de Aiven).
   - `APP_PUBLIC_URL`: pon `https://tu-app.vercel.app` (la actualizas con tu URL exacta al terminar el paso 3).
   - *(Opcional correo real)* En `sharenotes-ms-email`: `SMTP_HOST`, `SMTP_USER`, `SMTP_PASS`.
4. Al desplegar `sharenotes-backend`, las tablas y datos semilla se crean automáticamente en Aiven.
5. Verifica `https://<tu-backend>.onrender.com/api/health` (`"database": "up"`).

## 3. Vercel (Frontend)
1. En [Vercel](https://vercel.com/new) importa el repositorio con **Root Directory = `frontend`**.
2. En **Environment Variables** agrega:
   - `VITE_API_URL` = `https://<tu-backend>.onrender.com/api`
3. Haz **Deploy**, copia la URL de Vercel y pégala en `APP_PUBLIC_URL` dentro de Render (`sharenotes-backend` → Environment).
