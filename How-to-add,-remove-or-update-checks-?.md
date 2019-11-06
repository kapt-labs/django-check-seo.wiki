# I'm lost! Why are there so many files?

The main reason to the unusual organization of this module is to provide a simple & clean interface to create your own checks.

![](https://user-images.githubusercontent.com/45763865/68222147-d4417300-ffea-11e9-9d53-12287c2c9dac.png)

----

### What is the meaning of all those files ?

Each file is a check and will be performed one time using data in `site` (who is an instance of `Site` class).

### What is the file `launch_checks.py` for ?

It includes all files (i.e. checks), and executes them. You can update this file if you wish, it is your entry point into the application!

You (theoretically) do not need to update the content of views.py (where the rest of the check-seo-code is defined).