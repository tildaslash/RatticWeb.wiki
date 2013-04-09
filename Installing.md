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

* python-markdown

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

If you want to configure it to use LDAP see: [[LDAP]]. Change the database settings to match the ones you have just created.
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

## Apache setup
First follow your distributions instructions instructions to install Apache, and your CA's instructions to setup your SSL certificates.
The first thing you should then do is setup a redirect from HTTP to HTTPS. We use these settings on our Vagrant test boxes, but there are many ways to do it and ultimately its up to you. Replace FQDN and hostname with values appropriate to your server.

    NameVirtualHost *:80
    <VirtualHost *:80>
       ServerName {{ FQDN }}
       ServerAlias {{ hostname }}
       Redirect permanent / https://{{ FQDN }}/
    </VirtualHost>

Once you have the redirect setup, configure apache to server RatticDB and its static assets as follows:

    Alias /robots.txt /opt/apps/RatticWeb/static/robots.txt
    Alias /favicon.ico /opt/apps/Ratticweb/static/favicon.ico
    
    AliasMatch ^/([^/]*\.css) /opt/apps/RatticWeb/static/styles/$1
    
    Alias /media/ /opt/apps/RatticWeb/media/
    Alias /static/ /opt/apps/RatticWeb/static/
    
    <Directory /opt/apps/RatticWeb/static>
    Order deny,allow
    Allow from all
    </Directory>
    
    <Directory /opt/apps/RatticWeb/media>
    Order deny,allow
    Allow from all
    </Directory>
    
    WSGIScriptAlias / /opt/apps/RatticWeb/ratticweb/wsgi.py
    WSGIPythonPath /opt/apps/RatticWeb
    WSGIPassAuthorization On
    
    <Directory /opt/apps/RatticWeb/ratticweb>
      <Files wsgi.py>
        Order deny,allow
        Allow from all
      </Files>
    </Directory>

The paths should be changed if you installed RatticWeb at a different location.

You should now be able to start apache, and login with the demo credentials. We suggest that you create your own account, and delete the admin user as soon as possible. Make sure that you make yourself into a staff member.
