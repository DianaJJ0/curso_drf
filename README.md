# 🚀 Proyecto curso_api - Django REST Framework

## Descripción

Este proyecto es una API desarrollada con Django y Django REST Framework, orientada a la formación y práctica de desarrollo backend.
El objetivo es aprender las bases de la arquitectura REST y la estructura de un proyecto profesional en Django, creando módulos para gestión de usuarios (**accounts**), catálogo de productos o recursos (**catalogo**) y una interfaz básica (**frontend**).
A lo largo de varios talleres y actividades, se ampliará el proyecto con funcionalidades reales y buenas prácticas.

---

## Estructura inicial

```
curso_drf/
│
├── .venv/
├── accounts/
├── catalogo/
├── curso_api/
├── frontend/
├── db.sqlite3
├── manage.py
```

---

## Paso a paso: Configuración y primer proyecto DRF

### 1. Clona el repositorio (si aplica)
```bash
git clone https://github.com/TU_USUARIO/TU_REPO.git
cd TU_REPO
```

---

### 2. Crea y activa el entorno virtual

#### **Windows (bash)**
```bash
python -m venv .venv
.venv\Scripts\activate
```

#### **Linux / Mac**
```bash
python3 -m venv .venv
source .venv/bin/activate
```

---

### 3. Instala las dependencias principales

```bash
pip install django djangorestframework drf-yasg
```

---

### 4. Crea el proyecto base Django

> Si ya existe la carpeta y archivos, este paso no es necesario.

```bash
django-admin startproject curso_api .
```

---

### 5. Crea las aplicaciones iniciales

```bash
python manage.py startapp accounts
python manage.py startapp catalogo
python manage.py startapp frontend
```

---

### 6. Configura el archivo `settings.py`

Asegúrate de que tu archivo `curso_api/settings.py` tenga las siguientes apps en `INSTALLED_APPS` y la configuración básica de DRF:

```python
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    # Apps de terceros
    "rest_framework",
    "drf_yasg",
    # Apps locales
    "accounts",
    "catalogo",
    "frontend",
]

REST_FRAMEWORK = {
    "DEFAULT_AUTHENTICATION_CLASSES": [
        "rest_framework.authentication.SessionAuthentication",
        "rest_framework.authentication.TokenAuthentication",
    ],
    "DEFAULT_PERMISSION_CLASSES": [
        "rest_framework.permissions.AllowAny",
    ],
}
```

---

### 7. Ejecuta migraciones iniciales

Esto crea la base de datos `db.sqlite3`:

```bash
python manage.py migrate
```

---

### 8. Crea el superusuario para acceder al admin

```bash
python manage.py createsuperuser
```

---

### 9. Inicia el servidor de desarrollo

```bash
python manage.py runserver
```

Accede al panel de administración desde el navegador:

```
http://127.0.0.1:8000/admin
```

---

## ¿Qué sigue?

A partir de esta base, el proyecto se ampliará con modelos, vistas, endpoints y toda la lógica de negocio necesaria para la gestión de usuarios, recursos y frontend básico.

---

## Requisitos previos

- Tener instalado Python 3.x
- Tener pip actualizado
- Editor de código recomendado: Visual Studio Code

---

## Autoría

Este proyecto fue configurado en el contexto de talleres y actividades prácticas para la formación en backend con Django REST Framework.
