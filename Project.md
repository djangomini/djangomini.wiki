# Project structure

Project structure is the same as for regular Django project, but all applications are moved to `apps` directory. Don't forget to create `__init__.py` file inside this `apps` directory to make it visible to Python.

### Project structure looks like this

```
myproject/
..apps/
....app1/
....app2/
....urls.py
..wsgi.py
..settings.py
```
