# Recuerda+

Aplicación web móvil diseñada para ayudar a estudiantes a organizar sus tareas y exámenes con anticipación, evitando olvidos y entregas de último minuto.

## Funcionalidades principales

- Registro e inicio de sesión de usuarios con correo y contraseña.
- Creación, edición y eliminación de tareas y exámenes con materia, fecha y hora.
- Lista cronológica priorizada, filtros por tipo y control de estados (`pendiente`, `en progreso`, `hecho`).
- Calendario mensual interactivo con visualización y detalle de entregas.
- Recordatorios anticipados configurables (1, 3, 24 o 48 horas; 24 horas por defecto) y centro de avisos.
- Formulario de reporte de fallos y sugerencias.

## Tecnologías

- **Frontend:** HTML5, CSS3, JavaScript Vanilla
- **Backend:** Node.js, Express
- **Base de datos:** PostgreSQL

## Requisitos previos

- [Node.js](https://nodejs.org/)
- [PostgreSQL](https://www.postgresql.org/)

## Instalación y ejecución

1. Clona el repositorio e instala las dependencias:

   ```bash
   npm install
   ```

2. Crea tu archivo `.env` a partir de `.env.example` y configura tus variables de entorno:

   ```env
   DATABASE_URL=postgresql://postgres:postgres@localhost:5432/recuerda_db
   PORT=3000
   NODE_ENV=development
   ```

3. Ejecuta las migraciones de la base de datos:

   ```bash
   npm run migrate
   ```

4. Inicia el servidor:

   ```bash
   npm start
   ```

## Scripts disponibles

- `npm start` — Inicia la aplicación (`node server.js`).
- `npm run migrate` — Ejecuta las migraciones de la base de datos (`node scripts/migrate.js`).
- `npm run test:db` — Prueba la conexión a PostgreSQL (`node db.js`).
- `npm test` — Ejecuta las pruebas E2E (`node scripts/test-e2e.js`).
