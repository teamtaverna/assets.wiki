We use postgresql database. Ensure that your postgres server is up and running.

* Run all tests with this command

```
$ ./manage.py test
```

* Run all the tests in the package.tests module
```
$ ./manage.py test package.tests
```

* Run all the tests found within a package
```
$ ./manage.py test package
```

* Run just one test case
```
$ ./manage.py test package.tests.ClassTestCase
```

* Run just one test method
```
$ ./manage.py test package.tests.ClassTestCase.test_function
```
