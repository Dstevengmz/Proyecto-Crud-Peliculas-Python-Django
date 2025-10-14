# 🎬 Aplicación Web de Gestión de Películas

Este proyecto es una aplicación web desarrollada con Python y Django, utilizando MySQL como base de datos. Permite registrar, editar, eliminar y visualizar películas, así como subir imágenes asociadas a cada una.

## 🚀 Características

- Registro completo de películas (CRUD)
- Carga y almacenamiento de imágenes
- Interfaz web con Django Templates
- Conexión a base de datos MySQL

## 🛠️ Tecnologías utilizadas

- Python 3.x  
- Django  
- MySQL  
- HTML/CSS (Django Templates)  
- Bootstrap (opcional, si estás usando)  

## ⚙️ Instalación y configuración

1. Clona este repositorio:

```bash
https://github.com/Dstevengmz/Proyecto-Crud-Peliculas-Python-Django
cd nombre-del-repositorio
2. Crea un entorno virtual e instálalo:
python -m venv venv
source venv/bin/activate  # En Windows usa: venv\Scripts\activate
pip install -r requirements.txt
3. Configura la base de datos en settings.py
DATABASES = {
    'default': {
        'ENGINE': 'django.db.backends.mysql',
        'NAME': 'nombre_base_datos',
        'USER': 'tu_usuario',
        'PASSWORD': 'tu_contraseña',
        'HOST': 'localhost',
        'PORT': '3306',
    }
}
4. Aplica migraciones
python manage.py makemigrations
python manage.py migrate
5. Ejecuta el servidor
python manage.py runserver
```
