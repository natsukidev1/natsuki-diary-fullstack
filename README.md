# Natsuki's Diary - Full Stack App

Natsuki's Diary es una aplicación web completa para la gestión de un diario personal. Permite a los usuarios registrar sus pensamientos, asociarles estados de ánimo y visualizar su historia en una línea de tiempo íntima y segura.

## Arquitectura y Tecnologías

El proyecto está dividido en tres repositorios (backend, frontend e infraestructura):

* **Backend:** Python 3.12, FastAPI, SQLAlchemy, JWT (autenticación).
* **Frontend:** HTML5, Tailwind CSS, JavaScript (Vanilla).
* **Base de Datos:** PostgreSQL 16.
* **Infraestructura:** Docker, Docker Compose, Nginx.

## Cómo ejecutar el proyecto completo

Para levantar todo el stack (backend, frontend y base de datos) en tu máquina local, sigue estos pasos:

1. Clona este repositorio principal (el que contiene el archivo `docker-compose.yml`).
2. Clona el backend y el frontend en la misma carpeta, asegurándote de que las carpetas se llamen igual que en el `docker-compose.yml`:
   ```bash
   git clone https://github.com/natsukidev1/natsuki-diary.git natsuki_diary
   git clone https://github.com/natsukidev1/natsuki-diary-frontend.git natsuki_diary_frontend
   ```
3. Crea un archivo `.env` basándote en el archivo `.env.example`:
   ```bash
   cp .env.example .env
   ```
   *(Edita el `.env` con tus contraseñas y claves secretas).*
4. Levanta los contenedores:
   ```bash
   docker compose up -d --build
   ```
5. Crea las tablas iniciales en la base de datos:
   ```bash
   docker compose exec api python init_db.py
   ```

## Accesos del proyecto

* **Aplicación Web (Frontend):** http://127.0.0.1:8081
* **Documentación de la API (Backend):** http://127.0.0.1:8002/docs

## Autor

Natsuki (Desarrolladora)
