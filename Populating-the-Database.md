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



###Populate the Database


***

Next: [Building Tests for Models](https://github.com/DavidBarron/cs373-idb/wiki/Building-Tests-For-Models)