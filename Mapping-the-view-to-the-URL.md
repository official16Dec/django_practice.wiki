# urls.py

* Once the view is written, we must tell the web framework which URL should trigger that specific view.

* In Django, this is done in the application's `urls.py` file.

  - Import the View: Import the function or class from `views.py` into the `urls.py` file.
  - Define the URL Pattern: Use the path() function to map a URL pattern (a string or a regular expression) to the imported view.

### Example of URL configuration

```
from django.urls import path
from . import views

urlpatterns = [
   path('hello/' views.say_hello),
]

```