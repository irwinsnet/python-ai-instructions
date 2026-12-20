# Project Overview
`<add project overview here>`

## Repo Structure
The repository is a uv monorepo, with a main package and subpackages in in the /packages folder. The /README.md file describes the purpose of each package.

## Development Tools
- Use uv for managing virtual environments and packages.
- Use pytest for running automated tests.
- Use Ruff for linting
- Use Ty for type checking.

## Python Coding Standards
- Follow the PEP 8 style guide, except lines of code can be up to 88 characters long. Docstring lines should be limited to 80 characters.
- Use 4 spaces for indentation.
- Use type hints for all function signatures, except for argparse code in a `__main__.py` file.
- Write docstrings for public functions.
- There should not be any lines that contain only whitespace.
- Per the Google Python Style guide, only import modules. Don't import individual classes, functions, etc. The exception to this rule are imports from the standard library's `typing` module, and objects from `collections.abc` that are used for typing.
- Use comments sparingly and only to explain why something is done, not what is being done. The code should be self-explanatory.
- Use empty lines within functions to separate major sections of code, but do so sparingly.
- Avoid variable names shorter than 3 characters. Exceptions are allowed for loop variables, variables in comprehensions, and standard module aliases (e.g., `np` for NumPy, `pd` for pandas).

## Exception Handling
- Don't go overboard on exception handling. Only catch exceptions that you can handle or that are expected to occur.
- Avoid bare except clauses or catching `Exception`. Always specify the exception type. Deviations from this policy are appropriate in user interface code to keep an application from crashing (but log the error or otherwise display it to support troubleshooting).


## Architecture
I use a 3-tier architecture that I call model-view-feature (MVF). It's similar to model-view-viewmodel (MVVM), but simpler.
- Data structures and schemas are defined in the model layer.
- User interface code is defined in the view layer.
- Application features that don't fit neatly into the model or view layers go in the feature layer.
- View objects can have references to feature or model objects, and feature objects can have references to model objects.
- Model objects should be completely ignorant of both feature and view objects, and feature objects should be completely ignorant of view objects.
- There are model, view, and feature subfolders that contain the Python modules for each layer.

## Programming Principles
- Try to follow the single responsibility principle.
- Try to keep functions and methods short enough that the entire function or method can be viewed at once without scrolling.
- Adhere to command-query separation where appropriate.

## Automated Testing
Use Arrange-Act-Assert structure for tests. Place '# Arrange', '# Act', and '# Assert' comments before each section. Don't put a blank line before the comment lines.
- Simple tests might not have an arrange section.
- Use the `empty_output_folder` test fixture in /tests/conftest.py when files need to be saved to a temporary folder. This makes it easy for developers to inspect the files after the test.