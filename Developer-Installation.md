This is the process required to setup the Colonies project for development.

Requirements
------------
* [Python 3](https://www.python.org/downloads/) must be installed (and the below commands assume `pip` points to the Python 3 version of pip, not Python 2's pip).
* [Bower](http://bower.io/#install-bower) package manager

Setup commands
--------------
Once the above software is installed, the following commands run in the root of the project will install all the required dependencies.

    pip install -r "requirements.txt"
    bower install

Tests
-----
To test that everything is installed, the tests for the project can be run with the following command run in the root directory of the project:

    py.test

Note: All tests on the master branch *should* be working. If your tests don't pass, either something is wrong with your install or someone committed non-passing code.

Detailed Windows Setup
----------------------

* Install [Git](https://git-scm.com/download/win)
* Install [Python 3](https://www.python.org/downloads/)
    * Be sure to add Python 3 to PATH during installation
* Install Bower
    * The easiest way to get Bower is to install [Node](https://nodejs.org/en/)
    * Then in the command prompt run `npm install -g bower`
* Install [Postgres](http://www.enterprisedb.com/products-services-training/pgdownload#windows)
    * When asked for a superuser password, use `postgres`
    * Using Stack Builder at the end of installation is not necessary
* Add the Postgres bin to PATH manually. For me it was at `C:\Program Files\PostgreSQL\9.5\bin`. (There surely must be an easier way than manually doing this, but I didn't immediately see it)
* In the root directory of the project, run `pip install -r "requirements.txt"`
    * If you get an error about `pg_config`, you likely need to restart your command prompt after adding Postgres to PATH
    * If you get an error about `vcvarsall.bat`, manually install [psycopg2](http://www.lfd.uci.edu/~gohlke/pythonlibs/)
        * In command prompt, run `pip install wheel`
        * Download [psycopg2](http://www.lfd.uci.edu/~gohlke/pythonlibs/) (make sure you get it for the right version of Python and for the right architecture of your *Python* installation, or the install will give an error. It was `cp35`[Python 3.5] and `32bit`[even though Windows is 64 bit, Python was the 32 bit version] for me. Search for `psycopg`)
        * In the directory with the downloaded file run `pip install <name of whl file>`
* Clone the project by running `git clone https://github.com/Wilfcastle/colonies.git`
* In the root directory of the project, run `bower install`
* Run `createdb -U postgres colonies` and use `postgres` as the password
* Run `python djangoproject\manage.py migrate` to prep the database
* Run `py.test` in the root directory to insure all the tests pass
* Run `python djangoproject\manage.py runserver` to spin up the development server
* Visit `127.0.0.1:8000` in a browser