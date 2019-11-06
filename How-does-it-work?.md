The checks system used in this django module is not something you usually see in Python projects.

![image](https://user-images.githubusercontent.com/45763865/68307438-880a3780-00ab-11ea-9799-772338360d8e.png)

# I'm lost! Why are there so many files?

The main reason to the unusual organization of this module is to provide a simple & clean interface to create your own checks.


----

### What is the meaning of all those files ?

Each file is a check (or a group of checks on the same parameter), except `launch_checks.py` & `__init__.py`.

### What is the file `launch_checks.py` for ?

Since [a03d6599](https://github.com/kapt-labs/django-check-seo/commit/a03d6599ee7bb0a1a56ba94545c33a845df2e941), its purpose is to execute functions on submodules located in `django-check-seo.checks.*`.

That means you **only need to drop your file** in the `checks/` folder, and the script will import it and execute it **automatically** (so it's an example of [*automatic information processing*](https://en.wikipedia.org/wiki/Informatics#Etymology)).

### What is the file `__init__.py` for ?

It lists the files inside the `checks/` folder, then add the modules to the `__all__` var (it's the var that makes modules available in the `from . import *` in `launch_checks.py`)