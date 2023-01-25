# Flake8 Guide

 Flake8 docs 
https://flake8.pycqa.org/en/3.1.1/user/options.html

https://flake8.pycqa.org/en/3.1.1/user/options.html#cmdoption-flake8--hang-closing 

# to ignore specific set of errors
https://flake8.pycqa.org/en/3.1.1/user/options.html#cmdoption-flake8--enab

Git hook can be installed to execute flake8 before or during commit 
https://flake8.pycqa.org/en/3.1.1/user/options.html#cmdoption-flake8--install-hook


Flake 8 Error code Terms
E***/W***: pycodestyle errors and warnings
F***: PyFlakes codes (see below)
C9**: McCabe complexity plugin mccabe  [flake8]
# it's not a bug if we aren't using all of hacking, ignore:
# W503: line break before binary operator,
# F541: f-string is missing placeholders
# E126: continuation line over-indented for hanging indent  > further discussion needed
# E266: too many leading '#' for block comment  > used to mark important sections
# E722: do not use bare except  > further discussion needed
# F401: 'variable' imported but unused  > 304 warnings
# F403: 'from .v1.views import *' used; unable to detect undefined names  > 97 warnings
## F405: Name may be undefined, or defined from star imports: module
# F841: variable is assigned to but never used
# W503 line break before binary operator  > to fix W504 line break after binary operator



ignore = F541, E126, E266, E722, F401 ,F403, F405, F841, W503, E, W

exclude= migrations
count=True
hang_closing =True

max-line-length = 300




## noqa: CODE - ignore warning in specific line
## flake8: noqa  - add start of file to ignore entire file

#ignore migrations

#line to long E01
#imported but not used - F401
#f841 assigned never used

# 403 star, thats why 405 cant tell from variable is imported

# E127: continuation line over-indented for visual indent


## Ignored

# 236 errors for F541 in entire code base
# F541 f-string is missing placeholders - ex f'AlgoBulls: Error running cronjob #3' use if f-string not needed

# W504 line break after binary operator
# W503 line break before binary operator,
# ignored W503 to pass W504

# E722 do not use bare 'except'

# E266 too many leading '#' for block comment > used to mark important ex- ## AWS Settings

# https://www.flake8rules.com/rules/{CODE}.html  >> to find detail information about error code
asd
N8**: Naming Conventions plugin pep8-naming

# flake8: noqa - ignore entire file , add at top
noqa : E309   - ignore specific line


