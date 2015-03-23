# How to deploy the project - Locally

## Installation
### Data base
Install PostgresSQL
* Create user: `$ create user -s -r postgres`
* Create database: `$ sudo -i -u postgres`, `createdb 'forty-two-k'`



## Running Up
* Launch Database (PostgreSQL). Running on port 5432
* Launch Terminal

Start a virtual environment:
* Go to the project directory root: `$ cd 42K`
* Create a venv: `$ virtualenv -p /usr/bin/python2.7 venv` (AWS EB uses Python 2.7)
* Activate: `$ source venv/bin/activate` 
* Install the packages in the venv: `$ pip install -r requirements.txt`

Error: pg_config executable not found.
* If missing pg_config into your path?
* Check: `$ echo $PATH`
* Find path: Open PLSQL to find path and add `PATH=$PATH:/Applications/Postgres.app/Contents/Versions/9.4/bin` or permanently in `.bash_profile`

Migrate DB
* Make migrations: `$ python manage.py makemigrations` (no need if migrations has been done and commit in github). It will create migration files, such as `0003_auto.py` in folder `{modulename}/migrations`
* Run the migrations: `$ python manage.py migrate` (every time the DB schema changed)

Create Django superuser:
* `python manage.py createsuperuser` (only the first time, for a new DB) or `createsu`
* `python manage.py createfacebook`

Start the server
* Start the server `python manage.py runserver`. Website should be running at `http://localhost:8000/`

Notes:
* Port number is specified in file `filename.ext`
* Admin console: `http://localhost:8000/admin`


## Static files
* `python manage.py collectstatic`
(http://www.caktusgroup.com/blog/2014/11/10/Using-Amazon-S3-to-store-your-Django-sites-static-and-media-files/)

## Shut down
* Stop the server: `Control + C`
* Stop the venv: `$ deactivate`
* Stop the DB

Erase DB
* `dropdb forty_two_k`
* 