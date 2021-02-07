# Django
The web framework for perfectionists with deadlines. From the [Django website](https://www.djangoproject.com/)

Setting up Django is based on this [Djangogirls](https://tutorial.djangogirls.org/en/django_installation/) tutorial. This is a good reference if you need more explicit instructions or would like more info on why things are done a certain way. And as always, feel free to ask any questions on Slack.

## Initial setup
### Create a project folder
Somehow these commands are the same on Windows and Linux. Cool.
This makes a directory, and changed the current directory to be the folder that was just created.
```
$ mkdir dfhello
$ cd dfhello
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
> C:\Users\Name\dfhello> venv\Scripts\activate
```

### Installing Django
Windows and Linux:
```
$ pip install django
```

I am going to stop writing the tutorial here and see if this is the correct route to go.

## Create the Django project

Windows and Linux: (TODO: double check)
```
$ django-admin startproject Api .
$ python manage.py startapp paginatedApi
```

I'm trying this tut
https://chetanverma1.medium.com/working-with-paginated-rest-api-flutter-and-django-75c2be1c55d1

I wonder if this will work

<script src="https://gist.github.com/chetan-cv/5c0943dc90fb1c28f212405c2863d738.js"></script>



















