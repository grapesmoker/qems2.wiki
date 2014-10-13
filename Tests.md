#Running tests

This repository includes some tests under `qems2/qsub/tests/`. To run them, do:

    python manage.py test qems2/qsub/tests/

Before merging changes into the repository, you should ensure that all tests pass. If a test does _not_ pass, you should either:

1. Determine what you broke in your code, and fix it so that the test passes; or,
2. Determine why the test is no longer correct (e.g. new functionality or other breaking changes) and update the test accordingly.

#Writing tests

Basically, you should follow the Django guide to [writing and running tests](https://docs.djangoproject.com/en/dev/topics/testing/overview/). One point in particular to keep in mind - tests that interact with the database should inherit from `django.test.TestCase`. Tests that do not interact with the database should inherit from `unittest.TestCase`.