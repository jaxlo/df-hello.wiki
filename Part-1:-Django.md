# Django
The web framework for perfectionists with deadlines. From the [Django website](https://www.djangoproject.com/)

Setting up Django is based on this [Djangogirls](https://tutorial.djangogirls.org/en/django_installation/) tutorial. This is a good reference if you need more explicit instructions or would like more info on why things are done a certain way. And as always, feel free to ask any questions on Slack.

## Initial setup
### Create a project folder
Somehow these commands are the same on Windows and Linux. Cool.
This makes a directory, and changed the current directory to be the folder that was just created.
```
$ mkdir df-hello
$ cd df-hello
```

We are currently in the root directory of our project. Now, let's make a place for the Django code. And move into it
```
$ mkdir django
$ cd django
```
The current directory structure should look like this:
```
df-hello
├── django (You are currently here)
└── flutter
```

### Virtual environments
We need to create a virtual environment. This is a separate version of all of your Python packages and is standard practice when deploying Python code.

Windows and Linux:
```
$ python3 -m venv venv
```

### Start your virtual environment
Linux:
```
$ source venv/bin/activate
```

Windows: (Replace the path on the left with yours)
```
> C:\Users\Name\df-hello\django> venv\Scripts\activate
```

### Installing Django
Windows and Linux:
```
$ pip install django djangorestframework
```

## Create the Django project
We are now going to build a REST framework. This portion is based on a [Medium](https://chetanverma1.medium.com/working-with-paginated-rest-api-flutter-and-django-75c2be1c55d1) tutorial

Windows and Linux:
```
$ django-admin startproject Api .
$ python manage.py startapp paginatedApi
```

Your directory structure should look like this:
```
df-hello
├── django
│   ├── Api
│   │   ├── asgi.py
│   │   ├── __init__.py
│   │   ├── __pycache__
│   │   ├── settings.py
│   │   ├── urls.py
│   │   └── wsgi.py
│   ├── db.sqlite3
│   ├── manage.py
│   ├── paginatedApi
│   │   ├── admin.py
│   │   ├── apps.py
│   │   ├── __init__.py
│   │   ├── migrations
│   │   ├── models.py
│   │   ├── __pycache__
│   │   ├── tests.py
│   │   └── views.py
│   └── venv
└── flutter
```
This is the cool thing about Django. It does most of the work for you. I have a background in Flask and if we used that, we would need to make all of these files ourselves.

## Django configuration
Now we just need to configure Django in a way that works for Flutter.

Put this code inside the matching areas in these files.

settings.py
```
INSTALLED_APPS = [
     ...
    'rest_framework',
    'paginatedApi'
]
REST_FRAMEWORK = {
    'DEFAULT_PAGINATION_CLASS': 'rest_framework.pagination.LimitOffsetPagination',
    'PAGE_SIZE': 100
}
```

Then, add this file to the ``paginatedApi`` directory.
urls.py
```
from django.contrib import admin
from django.urls import path, include

urlpatterns = [
    path('admin/', admin.site.urls),
    path('paginatedApi/', include('paginatedApi.urls')),
]
```

## Pagination
Pagination is when you split data up across multiple pages or requests to the server. One of the ways we will use it is in searches. A user might search for all internships with the "programming" keyword and might get hundreds of matches in the database. We obviously don't want to send all of this data at once so we might just send the first 10 results. Then load 10 more results when the user gets to the bottom of the current results.

So let's configure it.

models.py
```
from django.db import models

# Create your models here.
class paginatedApiModel(models.Model):
    title = models.CharField(max_length=255,null=False,blank=False)
    subTitle = models.CharField(max_length=255,null=False,blank=False)

    def __str__(self):
        return self.title
```

Next, we need to define a new file called ``serializers.py`` under the ``paginatedApi`` directory.

serializers.py
```
from rest_framework import serializers
from .models import paginatedApiModel


class paginatedApiSerializers(serializers.ModelSerializer):
    class Meta:
        model = paginatedApiModel
        fields = '__all__'
```

Now we need to edit ``views.py``.

views.py
```
from django.core.exceptions import ObjectDoesNotExist
from rest_framework import generics
from rest_framework.pagination import PageNumberPagination
from rest_framework.response import Response
from .serializers import paginatedApiSerializers
from .models import paginatedApiModel

# Even though we've defined pagination class globally, we can still modify our pagination class by adding this:
class StandardResultsSetPagination(PageNumberPagination):
    page_size = 20
    page_size_query_param = 'page_size'
    max_page_size = 100


class paginatedApiView(generics.ListCreateAPIView):
    queryset = paginatedApiModel.objects.order_by("pk")
    serializer_class = paginatedApiSerializers
    # Defining pagination_class paramter with the class we just created
    pagination_class = StandardResultsSetPagination

    @staticmethod
    def post(request):
        serializer = paginatedApiSerializers(data=request.data)
        if serializer.is_valid():
            serializer.save()
            return Response({"msg": "data Added"}, status=200)
        return Response(serializer.errors, status=400)
```

## Migrations and testing

Not the paginated rest api is complete. Let's run migrations. This is a Django thing that applies changes in our models to the database automatically. This tutorial uses SQLite for now but we will eventually switch to an SQL server.

Create migrations
```
$ python manage.py makemigrations
```

Apply changes
```
$ python manage.py migrate
```

Now we can run it and check for errors
```
$ python manage.py runserver
```

And open browser and go to ``localhost:8000``

Now you should see the default Django page.

![Default page](https://external-content.duckduckgo.com/iu/?u=https%3A%2F%2Fmiro.medium.com%2Fmax%2F4340%2F1*nBBQDf475FO6GaEeVsVcpw.png&f=1&nofb=1)
We will disable this page later on but but for right now, it is a good way to check that the server is running correctly.

## Cleaning up
To stop running Django locally, enter ^c (CTRL + c) in the terminal.

And exit the virtual environment.
```
$ deactivate
```

Congrats! We just build a large portion of the backed for our website!

And we can close this Python project for now. Now we are going to look at Git and put the code on GitHub.