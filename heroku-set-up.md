## From https://devcenter.heroku.com/articles/django-app-configuration
* Added a Procfile

 `web: gunicorn myproject.wsgi`

* Added a requirement.txt file

`pipenv install gunicorn`
`pipenv install django-heroku`

* Added to the the top of setting.py

`import django_heroku`

* Added to the bottom of setting.py
`django_heroku.settings(locals())`

To load data
`heroku run python manage.py loaddata data.json`