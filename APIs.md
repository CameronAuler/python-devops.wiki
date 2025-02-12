# RESTful vs RESTless APIs

# Django REST (*RESTful*) API

### 1. Installing Dependencies
```
pip install django djangorestframework
```

### 2. Update `setup.py` in Root Directory
```
install_requires=[
    ...,
    "Django",
    "djangorestframework",
]
```

### 3. Navigate to `src/example_python_project/api/`
```
cd src/example_python_project/api/
```

### 4. Run the Django Project Create Command
```
django-admin startproject django_app .
```

### 5. Add `rest_framework` to `django_app/settings.py`
```
INSTALLED_APPS = [
    "django.contrib.admin",
    "django.contrib.auth",
    "django.contrib.contenttypes",
    "django.contrib.sessions",
    "django.contrib.messages",
    "django.contrib.staticfiles",
    "rest_framework",  # Add Django REST Framework
]
```

### 6. Add Allowed Hosts
Find the allowed hosts entry and add `'*'`
```
ALLOWED_HOSTS = ['*']
```

### 7. Use SQLite for database (*No Change Needed*)
```
DATABASES = {
    "default": {
        "ENGINE": "django.db.backends.sqlite3",
        "NAME": BASE_DIR / "db.sqlite3",
    }
}
```

### 8. Run the start command
*NOTE: Ensure you are still in the `src/example_python_project/api/` directory*
```
python manage.py startapp rest_api
```
This command will create:
```
src/example_python_project/api/rest_api/
```

### 9. Add Basic API
`src/example_python_project/api/rest_api/views.py`
```
from django.shortcuts import render
from django.http import JsonResponse

# Create your views here.
def health_check(request):
    """Health check endpoint for the Django API."""
    return JsonResponse({"status": "OK"})
```

`src/example_python_project/api/rest_api/urls.py` (*May need to be created manually*)
```
from django.urls import path
from .views import health_check

urlpatterns = [
    path("health/", health_check, name="health_check"),
]
```

`src/example_python_project/api/django_app/urls.py`
```
"""
URL configuration for django_app project.

The `urlpatterns` list routes URLs to views. For more information please see:
    https://docs.djangoproject.com/en/5.1/topics/http/urls/
Examples:
Function views
    1. Add an import:  from my_app import views
    2. Add a URL to urlpatterns:  path('', views.home, name='home')
Class-based views
    1. Add an import:  from other_app.views import Home
    2. Add a URL to urlpatterns:  path('', Home.as_view(), name='home')
Including another URLconf
    1. Import the include() function: from django.urls import include, path
    2. Add a URL to urlpatterns:  path('blog/', include('blog.urls'))
"""
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path("admin/", admin.site.urls),
    path("api/", include("example_python_project.api.rest_api.urls")),  # Include REST API routes
]
```

### 10. Run Migrations & Create Superuser
*NOTE: Ensure you are still in the `src/example_python_project/api/` directory*
```
python manage.py makemigrations
python manage.py migrate
python manage.py createsuperuser  # Follow the prompts
```

### 11. Run the server
```
python manage.py runserver
```
- visit: `http://127.0.0.1:8000/admin/`
- visit: `http://127.0.0.1:8000/api/health/`