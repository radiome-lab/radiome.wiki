## Guidelines
* Radiome and all radiome workflows require **Python 3.6 or above** to run. Python 2 is not supported.
* All code should have tests.
* Write docstrings for all public modules, functions, classes, and methods. [PEP 257](https://www.python.org/dev/peps/pep-0257) describes good docstring conventions. 
* Set up your editor to follow PEP 8 (remove trailing white space, no tabs, etc.). Check code with pyflakes / flake8.

## Naming conventions

### Module names
Use short, all-lowercase names. Example: _utils.py_.

### Class names
Use CapWords convention. Example: _ResourceKey_.

### Function and Variable Names
* Use _lower_case_with_underscores_ for public names. _single_trailing_underscore__ is used by convention to avoid conflicts with Python keyword.
* Use __single_leading_underscore_ for protected methods and instance variables. 
* Use ___double_leading_underscore_ to denote class-private names. 

### Constants
Constants are usually defined on a module level and written in _UPPER_CASE_WITH_UNDERSCORES_.

### Names to avoid
* Single character names except for counters, iterators or exception identifier in try/except.
* __double_leading_and_trailing_underscore__ names.

## Indentions and Line Length
### Indentions:
* 4 spaces (no tabs!).
* Avoid using more than five levels of indention.

### Line length:
* Maximum line length is 79 characters.
* Break a long line using “\”.

## Blank Lines
* Two blank lines between top-level definitions, one blank line between method definitions.
* One blank line between method definitions and between the class line and the first method.
* Use blank lines in functions, sparingly to indicate logical sections.

## Annotations
Function annotations([PEP 484](https://www.python.org/dev/peps/pep-0484)) and variable annotations([PEP 526](https://www.python.org/dev/peps/pep-0526)) are recommended to enable more powerful auto-completion and type checking(Example: [Google pytype](https://github.com/google/pytype)) in IDE. 

## Programming Recommendations
* Use properties for accessing or setting data where you would normally have used simple, lightweight accessor or setter methods. Properties should be created with the `@property` decorator.
* Prefer f-strings([PEP 498](https://www.python.org/dev/peps/pep-0498/)) over `%-formatting`, `str.format()`, and `string.Template` to improve readability.






