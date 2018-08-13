## Set up app config
* source: From https://devcenter.heroku.com/articles/django-app-configuration
* Best source overall: https://devcenter.heroku.com/articles/getting-started-with-python

* Added a Procfile

 `web: gunicorn epobs.wsgi`

* Added to the the top of setting.py

`import django_heroku`

* Added to the bottom of setting.py

`django_heroku.settings(locals())`

* Added a requirement.txt file

` pipenv install -r requirements.txt `

## deployed with git

* source : https://devcenter.heroku.com/articles/git

`git init`

`git add .`

`git commit -m "first commit`

`heroku create`

`git remote -v`

`heroku git:remote -a THE_GIVEN_APP_NAME_forestsomthing`

`git push heroku master`

`heroku run python manage.py makemigrations`

`heroku run python manage.py migrate`

## load data
`heroku run python manage.py loaddata data.json`