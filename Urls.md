# Urls

In Django project you need to define a list of url addresses and appropriate view handlers. And you can find that when your application rows - your urls don't match name conventions with views. This creates problems with understanding the project and opens a doors for new bugs.

We propose to use our auto-discoverable urls. It means that all your applications that starts from underscore - will be hidden from auto-discovery, as well as all views that starts from underscore. But all other apps and views will be open to external access via the url address.

All what you need is to define a url for a homepage and all other will be handled by our internal magic. When you will add new view handler - this url will be accessible from url address, and you don't need to add it manually to the `urls.py`.

Forget to tell. You also don't need to create `urls.py` file inside the application, because we auto-detect all your view handlers automatically. As result you need only one `urls.py` file in your project structure.

### Example of `apps/urls.py`

```python
# apps/urls.py
from djangotips import url
from apps.main.views import HomePageView

urlpatterns = url(
    homepage=HomePageView
)
```