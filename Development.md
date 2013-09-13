# Setting Up
Clone the repository

`git clone git@github.com:tildaslash/RatticWeb.git`

Change into the source dir

`cd RatticWeb`

Make sure you have development libraries installed

`sudo yum install mysql-devel openldap-devel`

Create a virtualenv for Rattic

`virtualenv ~/venv/RatticWeb`

Activate the virtualenv

`source ~/venv/RatticWeb/bin/activate`

Install dependencies with pip

`pip install -r requirements.txt`