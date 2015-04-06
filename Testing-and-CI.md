# Testing 
1. Code analysis
1. Unit tests + integration tests
1. Test Coverage


### Check code
* PyLint: run `pylint`

### Unit tests
* Django test framework: (Not set-up yet)

What to test:
* Views
* .. (to be defined)

#### Test coverage
* `coverage run manage.py test -v 2`
* `coverage html`

####Coverage
* Run coverage: `coverage run manage.py test -v 2`
* Generate report in html: `coverage html`

### Integration tests
* (Not set-up yet)


# Run the tests
* Local (PyCharm?)
* CodeShip (not set-up yet)


***

#### Articles

* Django Unit-tests (https://docs.djangoproject.com/en/1.7/internals/contributing/writing-code/unit-tests/)
* Django Test client (https://docs.djangoproject.com/en/1.7/topics/testing/overview/#module-django.test.client)

* http://toastdriven.com/blog/2011/apr/10/guide-to-testing-in-django/
* https://realpython.com/blog/python/testing-in-django-part-1-best-practices-and-examples/
* http://cilliano.com/2011/02/07/django-bdd-with-lettuce-and-splinter.html
* http://roverdotcom.github.io/blog/2013/12/12/phantomjs-selenium-and-django-headless-browser-testing-for-the-rest-of-us/
* http://blog.celerity.com/how-to-write-speedy-unit-tests-in-django-part-1-the-basics

* Test view with Selenium: https://medium.com/@unary/django-views-automated-testing-with-selenium-d9df95bdc926

Tools to use:
* Lettuce / Splinter ?
* Mock ?

#### Coding style:
* https://www.python.org/dev/peps/pep-0008/
(http://python.net/~goodger/projects/pycon/2007/idiomatic/handout.html)
* http://google-styleguide.googlecode.com/svn/trunk/pyguide.html