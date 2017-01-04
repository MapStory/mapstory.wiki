Tests
=====

## Unit tests

To run the unit tests:

1. Start the vagrant machine with `vagrant reload` or `vagrant up` . 
2. Start the vagrant shell with `vagrant ssh`

Inside the vagrant shell:

```bash
# Go to the working directory
cd /srv/git/mapstory/mapstory/

# Change users
sudo su mapstory
workon mapstory

# Run all tests
coverage run ./manage.py test; coverage report; coverage html -d cover

# Run box tests only
python manage.py test mapstory.apps.boxes.tests
```

### Including unit tests

For tests to be included in the automated testing they must be imported inside the file `mapstory/test.py`
like this: 

```python
# Import box tests into automated testing
from apps.boxes.tests import *
``` 

## End-to-end tests

For running end-to-end tests:

### 1: Install Protractor

The following needs to be installed on your system for running e2e tests:

- `protractor`
- `webdriver-manager`

To install both:

**1.1** Go to http://www.protractortest.org/#/ and follow the install instructions.

**1.2** Get the webdriver by running :
`webdriver-manager update`

*Optional config*

**1.3** To set the browser used modify this line inside:
 `tests/js/conf.js`

`browserName: 'chrome'` or `browserName: 'firefox'`

### 2: Start the server

Start the server with `vagrant up` or `vagrant reload` 

### 3: Start the webdriver

On another shell `cd` into `mapstory/tests` and run the script 
`./startWebDriver.sh`. 

### 4: Run the tests with protractor

On another shell `cd` into `mapstory/tests` and run the script `./runE2ETests.sh`

