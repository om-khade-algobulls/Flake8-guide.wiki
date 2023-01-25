# Flake8 Integration

We are using Flake8 to detect errors and inconsistencies in our code. Flake8 is a powerful tool for enforcing best practices and maintaining code quality.

## Running flake8

To run Flake8 on all files in the current directory, use the command `flake8 .`. This will check all Python files in the current directory and its subdirectories for errors and warnings, according to the rules specified in the `.flake8` configuration file.

## Resources

- The official Flake8 documentation can be found at <https://flake8.pycqa.org/en/3.1.1/index.html>

## Flake8 Error Codes

Flake8 uses the following error codes to indicate specific issues in the code:

- **`E***`**: pycodestyle errors
- **`W***`**`: pycodestyle warnings
- **`F***`**: PyFlakes codes
- **`C9**`**: McCabe complexity plugin (mccabe)
- **`N8**`**: Naming Conventions plugin (pep8-naming)

## Configuration

The Flake8 configuration file is located at the root of the project and it is named `.flake8`. The current configuration file includes the following options:

<pre>
ignore = F541, E126, E266, E722, F401 ,F403, F405, F841, W503, E, W
exclude= migrations
count=True
hang_closing =True
max-line-length = 300
</pre>

- `ignore`: This option tells Flake8 to ignore specific error codes.

- `exclude = migrations`: This option tells Flake8 to exclude the migrations folder from its analysis.

- `count=True`: This option tells Flake8 to print the total number of errors.

- `hang_closing =True`: This will prefer that you hang the closing bracket rather than match the indentation.

- `max-line-length = 300`: This option sets a maximum line length of 300 characters we get warning if line length is more than 300.

### Currently we are ignoring following codes

- W503: line break before binary operator

- F541: f-string is missing placeholders

- E126: continuation line over-indented for hanging indent  > further discussion needed

- E266: too many leading '#' for block comment

- E722: do not use bare except  > further discussion needed

- F401: 'variable' imported but unused  > 304 warnings in our project

- F403: unable to detect undefined names 'from .v1.views import *' used;  > 97 warnings in our project

- F405: Name may be undefined, or defined from star imports: module

- F841: variable is assigned to but never used

- W503 line break before binary operator  > Ignored to fix W504 line break after binary operator

## Future Improvenment

We are ignoring all `E***` and `W***` which are pycodestyle errors and warnings till we improve the existing code to fix all the warnings and errors related to pycodestyle.</br>

To see these errors and warnings run `flake8 .` after removing **E** and **W** from ignore in `.flake8` file in root folder.

All the required fixes to fix this errors are compleated branch [tools-to-find-error](https://github.com/algobulls/algobulls_backend_web/tree/tools-to-find-errors) and are to be merged with release with our daily pull requests.</br>

## Git Hooks
We can also set up git hooks to automatically run Flake8 on our code before committing. This helps to ensure that all code changes are checked for errors before they are added to the project.

More information on this at <https://flake8.pycqa.org/en/3.1.1/user/using-hooks.html#using-version-control-hooks>

## Additional Information

- To ignore specific lines, you can add `# noqa: CODE` at the end of the line or `# noqa: CODE1, CODE2` to ignore multiple code
- here code refers to error codes for example `E126`
- To ignore entire file, you add `# flake8: noqa` at the top of the .py file
- To find detailed information about a specific error code, visit <https://www.flake8rules.com/rules/{CODE}.html>
  
## Conclusion

By integrating Flake8 into our project and following best practices, we can ensure that our code is of high quality and free of errors. This makes it easier to maintain and improve our code over time.
