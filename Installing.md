# Installing RatticDB
## OS Install
Because RatticWeb doesn't make any attempt to keep passwords encrypted in the database we strongly recommend that you install it on a disk encrypted partition. You can choose to encrypt the entire system, in which case console access will be required on a reboot, or you can simply choose to only encrypt the database partiton, in which case you could decrypt the volume via SSH.
What you do is your decision but a few rules always apply:

* When in doubt, err on the side of caution

* The physical security of the box is paramount

* Analyse the impact and risk of a breach before deciding on actions


RatticWeb is known to run on RHEL with MySQL, it will most likely also run on SQLite, Postgres and other distributions, but it doesn't get as rigorous testing.
Software that should be installed:

* Django 1.4.3

* Django South 0.7.6

* Django Tastypie 0.9.12

* PyCrypto

* Apache

* mod_ssl

* mod_wsgi

* MySQL

* MySQL-python

## Application Install
We suggest installing the application into /opt/apps/RatticWeb. Just extract one of the GitHub release tarballs from here ot /opt/appps to install this way: https://github.com/tildaslash/RatticWeb/tags

You should then create a directory for the static web files to go, we suggest /opt/apps/RatticWeb/static.

You also need to setup a database for RatticDB, simply start MySQL and create a database, user and password. Grant the user permission to the database. Remember the password you'll need it later.

By default RatticWeb runs in debug mode using an SQLite database. To configure it create a /opt/apps/RatticWeb/ratticweb/local_settings.py file with the following contents:

    DEBUG = False
    
    DATABASES = {
        'default': {
            'ENGINE': 'django.db.backends.mysql', # Add 'postgresql_psycopg2', 'postgresql', 'mysql', 'sqlite3' or 'oracle'.
            'NAME': 'rattic',                      # Or path to database file if using sqlite3.
            'USER': 'rattic',                      # Not used with sqlite3.
            'PASSWORD': 'allthepass',                  # Not used with sqlite3.
            'HOST': '',                      # Set to empty string for localhost. Not used with sqlite3.
            'PORT': '',                      # Set to empty string for default. Not used with sqlite3.
        }
    }
    
    STATIC_ROOT = '/opt/apps/RatticWeb/static'

Change the database settings to match the ones you have just created.
To create and setup the database you should now run the following commands:

    cd /opt/apps/RatticWeb/
    ./manage.py syncdb --noinput
    ./manage.py migrate --all

and to populate the static files directory:

    cd /opt/apps/RatticWeb/
    ./manage.py collectstatic -c --noinput

and finally to create an initial user account (Username: admin, Password: rattic) do this:

    cd /opt/apps/RatticWeb/
    ./manage.py demosetup
