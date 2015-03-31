####The 4.x release has been rewritten in Python for reasons.

Choosing Python + Qt over Bash + Gambas had the following advantages:
 1. no glue code, Python bindings for Qt are used (PyQt4) thus calling sub-processes is avoided as much as possible with native exceptions handling that are used across backends and frontends
 2. porability, Qt has support for many platforms and architectures which the less used Gambas does not (or didn't at the time).
 3. Python is duck-typed language which allows various things to be done with the same codebase and a hand full of tricks
 4. errors catching was a pain, with Bash everything has to either be trapped or a code-block behind a statement had to be in place with a function what do when something bad happens. with Python all of the errors are exposed and trown at you right away when they happen but the cool part is that they are (sorta) categorized and the program can react according to the error and if possible try to its best to attempt to fix, cleanup, or something else for better results and user experience.