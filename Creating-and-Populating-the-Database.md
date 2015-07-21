We followed [this](https://www.digitalocean.com/community/tutorials/how-to-install-and-configure-django-with-postgres-nginx-and-gunicorn) tutorial to create and populate our database.

###Creating The Database

First install PostgreSQL with:

    >sudo apt-get install libpq-dev python-dev
    >sudo apt-get install postgresql postgresql-contrib

Next, set up the server with:

    >sudo su - postgres

Your terminal should now read `postgres@yourserver`. To create your database and a user run:

    >createdb mydb
    >createuser -P admin

Grant the user `admin` access to the database with:

    >psql
    >GRANT ALL PRIVILEGES ON DATABASE mydb TO admin;
    >ALTER USER admin WITH SUPERUSER;

You'll need to install a backend for PostgreSQL. We'll use Psycopg2:

    >pip install psycopg2

Edit the Django project's `settings.py` to include the following:

    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.postgresql_psycopg2', # Add 'postgresql_psycopg2', 'mysql', 'sqlite3' or 'oracle'.
            'NAME': 'mydb',                      # Or path to database file if using sqlite3.
            # The following settings are not used with sqlite3:
            'USER': 'myuser',
            'PASSWORD': 'password',
            'HOST': 'localhost',                      # Empty for localhost through domain sockets or           '127.0.0.1' for localhost through TCP.
            'PORT': '',                      # Set to empty string for default.
        }
    }

###Populating the Database

In the main project folder (`/yafootballdb/`) there are 3 files named `create_divisions.py`, `create_teams.py`,  and `create_players.py`. Running these files with the Django shell will populate the database.

    >python3 manage.py migrate
    >python3 manage.py shell < create_divisions.py
    >python3 manage.py shell < create_teams.py
    >python3 manage.py shell < create_players.py

They must be run in that order.


***

Next: [Building Tests for Models](https://github.com/DavidBarron/cs373-idb/wiki/Building-Tests-For-Models)