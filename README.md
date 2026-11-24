## Integrantes:
- Ana Milena Zuñiga
- Aura Camila Arteaga Castillo
- Jhonatan Mauricio Muchavisoy Jajoy  
- Andres Botina


# 📚 ShareNotes — Plataforma Universitaria de Apuntes & Comunidad

![CI Status](https://img.shields.io/github/actions/workflow/status/Sharet-Notes-proyecto3/Share-Notes/ci.yml?branch=main&label=CI%20Pipeline)
![Node.js](https://img.shields.io/badge/Node.js-20.x-green)
![TypeScript](https://img.shields.io/badge/TypeScript-5.x-blue)
![React](https://img.shields.io/badge/React-18.x-61dafb)
![Express](https://img.shields.io/badge/Express-4.x-lightgrey)
![MySQL](https://img.shields.io/badge/MySQL-8.x-orange)

**ShareNotes** es una plataforma colaborativa integral para estudiantes y docentes universitarios diseñada para compartir apuntes, interactuar en foros de estudio por materias, generar reportes PDF y recibir notificaciones automáticas por correo electrónico.

---

## 🏛️ Arquitectura del Sistema (Monorepo)

El repositorio está estructurado en módulos desacoplados y microservicios:

```text
Share-Notes/
├── .github/workflows/       # Pipeline de Integración Continua (GitHub Actions)
├── backend/                 # API REST Principal (Express + TypeScript + MySQL)
│   ├── src/
│   │   ├── config/          # Conexión MySQL, migraciones y Swagger
│   │   ├── controllers/     # Controladores de Auth, Notes, Forum, Admin, Reports
│   │   ├── middlewares/     # Auth JWT, validación de roles, upload multer, errores
│   │   ├── routes/          # Rutas REST de la API
│   │   ├── services/        # Lógica de negocio y llamadas a microservicios
│   │   └── __tests__/       # 44 pruebas unitarias (Jest + ts-jest)
│   └── .env.example         # Plantilla de variables de entorno
├── frontend/                # Aplicación Web SPA (React + Vite + Tailwind/CSS)
│   ├── src/
│   │   ├── components/      # Foro interactivo, Panel de administración, etc.
│   │   ├── App.jsx          # Vistas principales, autenticación, visor de apuntes
│   │   └── index.css        # Sistema de estilos y animaciones
│   └── vite.config.js
├── ms-pdf/                  # Microservicio de Generación de Reportes PDF (Port 4001)
│   └── src/index.js         # Endpoint /generate con PDFKit
├── ms-email/                # Microservicio de Notificaciones por Correo (Port 4002)
│   ├── src/index.js         # Endpoint /notify con Nodemailer + plantillas HTML
│   └── .env.example         # Configuración SMTP
└── start-all.ps1            # Script de inicio rápido de todos los servicios en Windows
```

---

## ✨ Funcionalidades Principales

1. **🔐 Autenticación & Control de Acceso (RBAC):**
   - Registro e inicio de sesión con JWT y contraseñas hasheadas (`bcryptjs`).
   - 4 niveles de roles: `Estudiante`, `Docente`, `Moderador` y `Administrador`.
2. **📝 Gestión de Apuntes & Códigos QR:**
   - Carga y visualización de archivos PDF e imágenes (JPG/PNG).
   - Generación automática de código QR único por apunte para compartir rápidamente en móviles.
   - Búsqueda en tiempo real por materia, título o autor.
3. **💬 Foro de Preguntas y Discusión:**
   - Creación de hilos de discusión por materias.
   - Respuestas anidadas y sistema de votación de utilidad ("voto útil").
4. **🛡️ Panel de Administración y Moderación:**
   - Lista y filtrado de usuarios con capacidad de suspender/reactivar y cambiar roles en vivo.
   - Gestión y resolución de reportes de contenido.
5. **🔌 Microservicios Asíncronos:**
   - **MS-PDF (4001):** Exportación de reportes resumidos de apuntes y actividad.
   - **MS-Email (4002):** Envío automático de correos con formato HTML al publicar nuevo contenido.

---

## 🚀 Instalación y Puesta en Marcha

### 1. Requisitos Previos
- **Node.js** v20 o superior
- **MySQL Server** (ej. mediante XAMPP, Docker o servicio local en el puerto `3306`)
- **Docker** y **Docker Compose** *(opcional, para ejecutar todos los servicios en contenedores)*

---

### 2. Configurar Variables de Entorno

Copia los archivos de ejemplo y configura tus credenciales locales:

```bash
# En backend
cp backend/.env.example backend/.env

# En ms-email
cp ms-email/.env.example ms-email/.env
```

---

### 3. Migrar la Base de Datos

Asegúrate de que tu servicio MySQL esté corriendo y ejecuta la migración para crear las tablas necesarias:

```bash
cd backend
npm install
npm run db:migrate
```

> **Bases de datos existentes:** si el catálogo de materias quedó duplicado o no aparecen las materias de los semestres 7-10, ejecuta `npm run db:repair-catalog`. El script consolida duplicados, remapea referencias e inserta las materias faltantes.

---

### 4. Iniciar Todos los Servicios

#### Opción A: Script de un solo comando (Recomendado en Windows)
En la raíz del proyecto ejecuta:
```powershell
.\start-all.ps1
```

#### Opción B: Iniciar manualmente en terminales separadas

- **Terminal 1 — Backend (Puerto 3000):**
  ```bash
  cd backend
  npm install
  npm run dev
  ```

- **Terminal 2 — Frontend (Puerto 5173):**
  ```bash
  cd frontend
  npm install
  npm run dev
  ```

- **Terminal 3 — Microservicio PDF (Puerto 4001):**
  ```bash
  cd ms-pdf
  npm install
  npm run dev
  ```

- **Terminal 4 — Microservicio Email (Puerto 4002):**
  ```bash
  cd ms-email
  npm install
  npm run dev
  ```

---

## 🐳 Ejecución con Docker

El archivo `docker-compose.yml` orquesta los 5 servicios del sistema (`db`, `backend`, `frontend`, `ms-pdf` y `ms-email`). Todos los comandos deben ejecutarse desde la raíz del proyecto.

> **Nota:** en instalaciones recientes de Docker (Compose V2) también puedes usar `docker compose` (sin guion) en lugar de `docker-compose`.

### Comandos principales

| Acción | Comando |
|---|---|
| Construir imágenes e iniciar por primera vez (o tras cambios en código/configuración) | `docker-compose up -d --build` |
| Iniciar todos los contenedores en segundo plano (sin reconstruir) | `docker-compose up -d` |
| Crear/actualizar tablas de la base de datos (primera vez o tras `down -v`) | `docker-compose exec backend node dist/config/migrate.js` |
| Verificar estado y puertos activos | `docker-compose ps` |
| Ver logs en tiempo real (todos los servicios) | `docker-compose logs -f` |
| Ver logs de un servicio específico (`backend`, `db`, `frontend`, `ms-pdf`, `ms-email`) | `docker-compose logs -f backend` |
| Reiniciar un servicio específico | `docker-compose restart backend` |
| Detener y eliminar los contenedores (conserva los datos de MySQL y archivos) | `docker-compose down` |
| Detener contenedores y eliminar volúmenes (reinicia la base de datos desde cero) | `docker-compose down -v` |

### Puertos expuestos en Docker

- **Frontend:** `http://localhost` (puerto `80`)
- **Backend (API):** `http://localhost:3001/api` (puerto interno `3000`)
- **Swagger UI (Docker):** `http://localhost:3001/api/docs`
- **Health Check (Docker):** `http://localhost:3001/api/health`
- **MySQL:** `localhost:3306`
- **Microservicios (`ms-pdf`, `ms-email`):** accesibles solo en la red interna de Docker (`4001`, `4002`)

> **Primera ejecución / reinicio de base de datos:** después de ejecutar `docker-compose up -d --build` por primera vez (o tras `docker-compose down -v`), ejecuta `docker-compose exec backend node dist/config/migrate.js` para asegurar que todas las tablas y el catálogo inicial existan en MySQL.

> **Conflictos de puertos:** si un servicio local de MySQL ya utiliza el puerto `3306` en Windows, detén primero el servicio desde PowerShell como Administrador (`Get-Service *mysql*` y luego `net stop <NombreDelServicio>`, por ejemplo `net stop MySQL92`) antes de ejecutar `docker-compose up -d --build`.

---

## 📖 Documentación Interactiva de la API (Swagger UI)

Con el backend en ejecución, accede a la especificación completa e interactiva de endpoints:

- **En local:** 👉 **[http://localhost:3000/api/docs](http://localhost:3000/api/docs)**
- **Con Docker:** 👉 **[http://localhost:3001/api/docs](http://localhost:3001/api/docs)**

---

## 🧪 Pruebas Unitarias y Calidad (CI/CD)

El proyecto incluye una suite de **44 pruebas unitarias** con Jest que validan controladores, modelos, validaciones y lógica de negocio.

Para ejecutar las pruebas localmente:
```bash
cd backend
npm test
```

Cada `push` o `pull request` en la rama `main` dispara automáticamente el pipeline de **GitHub Actions** (`ci.yml`), verificando:
- ✅ Compilación estricta de TypeScript (`npx tsc --noEmit`)
- 🧪 Ejecución y pase de pruebas unitarias (`npm test`)
- 🔌 Verificación del arranque de los microservicios (`ms-email`, `ms-pdf`)
- ⚛️ Compilación y build del frontend (`npm run build`)
