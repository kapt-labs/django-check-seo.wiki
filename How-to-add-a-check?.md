Each of our checks is a file located in the `/path/to/your/site-packages/django-check-seo/checks_list/` folder (see [wiki - How does it work?](https://github.com/kapt-labs/django-check-seo/wiki/How-does-it-work%3F)), and need to follow some guidelines:

----

## Custom checks

The `launch_checks.py` file tries to import the `checks_list` folder located in your django project (same level than `manage.py`).

If it does not exist, nothing happens.

If it exists, it will execute the `important` & `run` functions in each of the modules that start with `checks.`.

**To properly reference the modules, you will need to create a `__init__.py` file in your folder (otherwise there will be `checks` in `sys.modules`, and not `checks.yourmodule`).**

#### `__init__.py` *([raw file](https://gist.githubusercontent.com/corentinbettiol/9e751abbd649e2b8f7d719bb0596333c/raw/ebad2470cd0bd6a506ad3761709bcac978a15259/__init__.py))*
```python
# Standard Library
import glob
from os.path import basename, dirname, isfile, join
import sys, json

from django.conf import settings

# list files
modules = glob.glob(join(dirname(__file__), "*.py"))

__all__ = []

# add them to __all__ so they can be imported
for module in modules:
    if (
        isfile(module)
        and not module.endswith("__init__.py")
    ):
        __all__.append(basename(module)[:-3])
```

#### Example of configuration:
![image](https://user-images.githubusercontent.com/45763865/69650861-84951b00-106f-11ea-8da2-5d6b78b4edac.png)

----

## How to add a problem/warning/success?

Each problem/warning/success is in fact a `CustomList` object.

### Importing

Since `django-check-seo` uses dashes in its name, just importing a submodule using `from django-check-seo.checks import custom_list` won't work.  
Use `importlib` instead:
```python
import importlib
custom_list = importlib.import_module("django-check-seo.checks.custom_list")
```


### Description:

![image](https://user-images.githubusercontent.com/45763865/70154038-2213ce80-16b0-11ea-8664-d64c29f72c2b.png)


| Name | Description |
| --- | --- |
| name | Name of the check (`str`) |
| settings | Settings of the check (`short str`) |
| found | What was found during the check (`short str`) |
| searched_in | The studied data (`list` - **warning: a string is a list of [chars](https://user-images.githubusercontent.com/45763865/70152020-bb40e600-16ac-11ea-91dd-15413d224951.png)!**) |
| description | Description of the check (`long str`) |

### Example:

This code:

![image](https://user-images.githubusercontent.com/45763865/70151660-276f1a00-16ac-11ea-9093-9e0a9f0224db.png)

... will create this success:

![image](https://user-images.githubusercontent.com/45763865/70151213-8c764000-16ab-11ea-958f-2982184ca32b.png)

----

## Wanna see some custom checks examples?

Take a look at the [`Custom Checks`](https://github.com/kapt-labs/django-check-seo/wiki/Custom-Checks) page, or follow this [direct link to a working gist](https://gist.github.com/corentinbettiol/9e751abbd649e2b8f7d719bb0596333c).