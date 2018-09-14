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


# Pushing updates

I tried hooking it up to github for automatic deploys, but it doesn't work because Heroku expects that the root of your Django app is the same as the root of the github repo. So here's what I did to push an update (the following taken from many Stack Overflow posts):

`heroku git:remote -a afternoon-fortress-89719`

`git subtree push -–prefix epobs-django heroku master`

`heroku run python manage.py migrate`

If the commit history gets messed up (i.e., we push something to heroku but not to github, and we want to overwrite it so heroku gets back in sync with github), use the --force flag:

`C:\Users\Tim\dev\gitWkCopy\epobs\master\epobs>git subtree split --prefix epobs-django master`

3b5834fd470e8da57fc0118f10d367f8b66e6712

`C:\Users\Tim\dev\gitWkCopy\epobs\master\epobs>git push heroku 3b5834fd470e8da57fc0118f10d367f8b66e6712:master --force`