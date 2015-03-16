# How to deploy the project - Locally

## Set up
### Data base
Install PostgresSQL
* Create user: `$ create user -s -r postgres`
* Create database: `$ sudo -i -u postgres`, `createdb 'forty-two-k'`

## Up
* Launch Database (PostgreSQL). Running on port 5432
* Launch Terminal

Start a virtual environment:
* Go to the project directory root: `$ cd 42K`
* Create a venv: `$ virtualenv venv`

> venv is using which version of python?
> shoud mention the version? `$ virtualenv -p /usr/bin/python0.0 venv`
> what version of python use our host AWB EB?

* Activate: `$ source venv/bin/activate` 
* Install the packages in the venv: `$ pip install -r requirements.txt`

>    Error: pg_config executable not found.
     Please add the directory containing pg_config to the PATH
     or specify the full executable path with the option:
     python setup.py build_ext --pg-config /path/to/pg_config build ...
     or with the pg_config option in 'setup.cfg'.
     ----------------------------------------
     Command "python setup.py egg_info" failed with error code 1 in /private/var/folders/_y/srjb6gp10nb1sg5jy3kh0cg80000gn/T/pip-build-6p3eh8_w/psycopg2


Migrate DB?
* migrate
* 

Start the server
* Start the server `python manage.py runserver`

> (venv)MacBook:42K sbeignez$ python manage.py runserver
> Traceback (most recent call last):
> File "manage.py", line 8, in <module>
> from django.core.management import execute_from_command_line
> ImportError: No module named 'django'

* Website should be running at `http://localhost:8000/`

Notes:
* Port number is specified in file filename.ext
* Admin console: `http://localhost:8000/admin`



## Shut down
Stop the server: `Control + C`
Stop the venv: `$ deactivate`