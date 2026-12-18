# Sistema de Registro Académico

Aplicación web desarrollada con Python y Flask para registrar estudiantes, calcular sus resultados y mostrar una tabla con los registros.

## Archivos
- `app.py`: aplicación Flask y lógica del algoritmo.
- `templates/index.html`: formulario y tabla de resultados.
- `requirements.txt`: dependencias.

## Ejecutar localmente
```bash
pip install -r requirements.txt
python app.py
```
Abra `http://127.0.0.1:5000`.

## Publicar en Render
- Build Command: `pip install -r requirements.txt`
- Start Command: `gunicorn app:app`

La aplicación lee el puerto desde la variable de entorno `PORT` cuando se ejecuta directamente con Python. Gunicorn administra el puerto al iniciarse con `gunicorn app:app`.

En Render, se recomienda definir la variable de entorno `SECRET_KEY` con un valor privado y seguro.

## Nota sobre los datos
Los registros se conservan en la sesión del navegador. No se utiliza una base de datos, por lo que no son un almacenamiento permanente ni compartido entre usuarios.
