# Project structure

Project structure is very simplified compared to Django project. We don't have support of apps, and you will see that it can simplify your life a lot.

### Project structure looks like this

```
myproject/
..controllers/    # django views renamed to controllers
....blogs.py
....polls.py
..models/
....blogs.py
....polls.py
....users.py
..templates/
....blogs/
....polls/
..urls.py
..wsgi.py
..settings.py
```

Later you will see that we use `from djangomini import ...` to use extended functionality.