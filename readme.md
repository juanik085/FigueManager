# FigueManager

Proyecto de Django que estoy haciendo en clase para aprender. Es un gestor de figuras.

## Cómo ponerlo en marcha

Crear el entorno virtual:

```
py -m venv env
```

Activar el entorno virtual:

```
env\Scripts\activate
```

Instalar las dependencias:

```
pip install -r requirements.txt
```

Crear la base de datos:

```
cd FigueManager
python manage.py migrate
```

Arrancar el servidor:

```
python manage.py runserver
```

Y se abre en http://127.0.0.1:8000

## Apps

- todos

## Notas

- En Mac o Linux se usa `python3` y `pip3`, y para activar el entorno `source env/bin/activate`.
- El entorno virtual y la base de datos no se suben a GitHub, hay que crearlos en local.