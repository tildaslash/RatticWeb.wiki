# Setting Up
Clone the repository

`git clone git@github.com:tildaslash/RatticWeb.git`

Change into the source dir

`cd RatticWeb`

Make sure you have development libraries installed

`sudo yum install mysql-devel openldap-devel python-devel python-virtualenv libxml2-devel libxslt-devel`

Create a virtualenv for Rattic

`virtualenv ~/venv/RatticWeb`

Activate the virtualenv

`source ~/venv/RatticWeb/bin/activate`

Install dependencies with pip

`pip install -r requirements.txt`

Confirm that your environment is working as expected

`./runtests.sh`

Create the database files
`./manage syncdb` 

Run DB migrations

`./manage.py migrate`

Start the server

`./manage.py runserver`

Browse to <http://127.0.0.1:8000/>

# Help files
Clone the help files

    cd ..
    git clone git@github.com:tildaslash/RatticWeb.wiki.git

Configure RatticWeb Help

    cat > RatticWeb/conf/local.cfg <<EOF
    [ratticweb]
    secretkey = [ENTER SOMETHING RANDOM HERE]
    debug = true
    
    [filepaths]
    help = ../RatticWeb.wiki
    EOF
