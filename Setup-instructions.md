Steps for setting up a fresh dev/testing environment:

`%path%> virtualenv venv`

`%path%> venv/scripts/activate`

Download or clone the /epobs-django/ project folder into %path%

`(venv) %path%> cd epobs-django`

`(venv) %path%/epobs-django> pipenv install -r requirements.txt`

`(venv) %path%/epobs-django> python manage.py migrate`

Load released data

`(venv) %path%/epobs-django> python manage.py loaddata fixtures/release/group.json`

`(venv) %path%/epobs-django> python manage.py loaddata fixtures/release/ledger_account.json`

`(venv) %path%/epobs-django> python manage.py loaddata fixtures/release/department.json`

Load test data

`(venv) %path%/epobs-django> python manage.py loaddata fixtures/test/user.json`

Run the server

`(venv) %path%/epobs-django> python manage.py runserver`

Beth's notes to run

`virtualenv -p `which python3.7` venv`
`source venv/bin/activate`