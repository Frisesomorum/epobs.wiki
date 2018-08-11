Steps for setting up a fresh dev/testing environment:

`%path%> virtualenv venv`

`%path%> venv/scripts/activate`

`(venv) %path%> pip install django`

`(venv) %path%> pip install django-widget-tweaks`

`(venv) %path%> pip install django-import-export`

`(venv) %path%> pip install django-debug-toolbar`

Download or clone the /epobs-django/ project folder into %path%

`(venv) %path%> cd epobs-django`

`(venv) %path%/epobs-django> python manage.py migrate`

`(venv) %path%/epobs-django> python manage.py runserver`

To load test data

`python manage.py loaddata test_data.json`

Create a superuser

`python manage.py createsuperuser`