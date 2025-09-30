## views.py

* Basically, it is a request-response handler.

* It acts as the controller in the Model-View-Controller(MVC) or Model-Template-View (MTV) architectural pattern.

* It receive the web request.

* It does process the request, which often involves  
  
  - interacting with models.
  - performing necessary business logic.

* Returns a response, which is typically

  - A `HttpResponse` object,
  - A redirect to another url
  - Data in format like a JSON

* Example of views.py

 
```
from django.http import HttpResponse  

def say_hello(request) :
   return HttpResponse('Hello World')

```
