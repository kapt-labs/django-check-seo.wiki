The checks system used in this django module is not something you usually see in Python projects.

![image](https://user-images.githubusercontent.com/45763865/69650339-bfe31a00-106e-11ea-8e38-6082440b088a.png)

# I'm lost! Why are there so many files?

The main reason to the unusual organization of this module is to provide a simple & clean interface to create your own checks.


----

## What is the meaning of all those files?

Each file is a check (or a group of checks on the same parameter), except `launch_checks.py` & `__init__.py`.

----

## What is the file `launch_checks.py` for?

Since [a03d6599](https://github.com/kapt-labs/django-check-seo/commit/a03d6599ee7bb0a1a56ba94545c33a845df2e941), its purpose is to execute functions named `run` & `important` on submodules located in `django-check-seo.checks_list.*` and in project folder (it looks for the `/path/to/your/project/checks_list/` folder (if it exists), and add its modules).

----

## What is the file `__init__.py` for?

It lists the files inside the `/path/to/site-package/django-check-seo/checks_file/` folder, then it adds the modules to the `__all__` var (it's the var that makes modules available in the `from . import *` in `launch_checks.py`)

----

## What are the functions inside checks files?

#### `importance()`

This is the function that tells `launch_checks` if the current check must be performed before the others, or if it doesn't matter.

Its only purpose is to return an int (the recommended use is between `1` and `5`).

The higher the number, the faster the function will be executed.

Since `check_keywords` populates the `site.keywords` var, it need to be executed before all the functions that will use `site.keywords` var.

#### `run()`

This is the main function of your file, the one that will do the check and that will populate the `site.warnings` and/or `site.problems` and/or `site.success` lists.

----

## What are the problems, warnings & success?

They are the results of the checks.

Each check will output its result in one of the three categories. Each category will be displayed with a different color:

![image](https://user-images.githubusercontent.com/45763865/69651405-5532de00-1070-11ea-8d1c-16d17d393abd.png)


----

## How do I add a check?

See [How to add a check?](https://github.com/kapt-labs/django-check-seo/wiki/How-to-add-a-check%3F).