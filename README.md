> **Trabajo Práctico - Ingeniería Web (2025)**
>
> Plataforma web integral desarrollada en **Django** para la administración de actividades y contenidos parroquiales.

Este proyecto fue desarrollado en grupo para la materia Ingenieria web. Es una aplicación web monolítica que permite gestionar usuarios, contenidos multimedia y búsquedas avanzadas.

## 🚀 Key Features

* **Motor de Búsqueda:** Implementación de **Haystack + Whoosh** para indexación y búsqueda rápida de contenidos dentro del sitio.
* **Gestión Multimedia:** Integración nativa con **Cloudinary** para almacenamiento y optimización de imágenes en la nube.
* **Infraestructura Moderna:**
    * Despliegue automatizado en **Render.com**.
    * Soporte para base de datos híbrida (SQLite en local / PostgreSQL en producción).
* **Seguridad y Correo:** Configuración de servidor SMTP (Gmail) y validaciones de seguridad de Django.

## 🛠 Tech Stack

### Backend & Framework
* **Lenguaje:** Python 3.12+
* **Framework:** Django 5
* **Gestor de Paquetes:** uv

### Servicios & Librerías
* **Búsqueda:** `django-haystack` + `Whoosh`
* **Storage:** `django-cloudinary-storage`
* **Frontend Assets:** `Whitenoise` (para servir estáticos eficientemente)
* **Forms:** `django-widget-tweaks`

### DevOps
* **Docker:** Contenerización completa para desarrollo y producción.
* **Render:** Configuración lista para despliegue (`build.sh` incluido).

## 📂 Estructura del Proyecto

El proyecto sigue la estructura estándar de Django con aplicaciones modulares:

```text
├── accounts/          # Gestión de usuarios y autenticación custom
├── sitio/             # Lógica principal del sitio web
├── parroquiaproject/  # Configuración (settings, urls, wsgi)
├── templates/         # Plantillas HTML globales
├── static/            # Archivos CSS/JS/Images
├── whoosh_index/      # Índices de búsqueda generados
├── Dockerfile         # Configuración de imagen
├── pyproject.toml     # Dependencias (formato moderno)
└── manage.py
