# 🧱 Estructura del Proyecto

Este proyecto está organizado para separar la lógica de negocio, la interfaz web y la base de datos. A continuación se describen los principales componentes:

---

## 🗂️ Carpetas y Archivos

| Archivo/Carpeta | Descripción |
|------------------|-------------|
| `app.py`         | Código principal de la aplicación Flask |
| `templates/`     | Archivos HTML con Jinja2 para la interfaz |
| `static/`        | Archivos CSS y JS si se requieren |
| `Dockerfile`     | Archivo para empaquetar la aplicación |
| `docker-compose.yml` | Levanta PostgreSQL y la app en un contenedor |
| `requirements.txt` | Lista de dependencias Python |
| `web.py`         | Archivo de entrada alternativo para entornos web |
| `.env`           | Variables de entorno (localmente) |

---

## 🧩 Dependencias clave

- Flask
- psycopg2
- matplotlib
- openpyxl

---

¿Quieres colaborar? Revisa primero el [Home](./Home.md) o abre un Pull Request.
