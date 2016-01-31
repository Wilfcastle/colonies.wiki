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

Windows Setup (Detailed)
------------------------

* Install [Git](https://git-scm.com/download/win)
* Install [Python 3](https://www.python.org/downloads/)
    * Be sure to add Python 3 to PATH during installation
* Install Bower
    * The easiest way to get Bower is to install [Node](https://nodejs.org/en/)
    * Then in the command prompt run `npm install -g bower`
