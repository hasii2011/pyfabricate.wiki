PyFabricate 0.9.0
---------------------

### Announcement
This is the second PyFabricate release.  PyFabricate is a Mac OS X application that simplifies the creation of Python projects. It is an opinionated version of what I think a Python project should look like. Additionally, it assumes usage of certain toolset that enables writing Python Mac OS X applications.  PyFabricate is customizable because of its usage of templates to create project files.

### Primary Enhancements
* PyFabricate allows the project name and module name to be different
* Bug fix PyFabricate detects pre-existing directories and does not allow the developer to overwrite them
* Bug fix where PyFabricate was not recognizing global or local pyenv Python versions
* Bug fix where the Python version was not correctly set in the generated .mypi.ini

The following are the additional issues addressed in this release: 

&nbsp;

* [18](https://github.com/hasii2011/pyfabricate/issues/18) Fix ExternalCommands.getPythonVersions() 
* [17](https://github.com/hasii2011/pyfabricate/issues/17) Fix when project directory already exists 
* [16](https://github.com/hasii2011/pyfabricate/issues/16) Trim Python version to just major.minor in .mypy.ini 
* [15](https://github.com/hasii2011/pyfabricate/issues/15) Update to latest Python 3.12 version 
* [14](https://github.com/hasii2011/pyfabricate/issues/14) Fix when project name has upper case characters 
* [13](https://github.com/hasii2011/pyfabricate/issues/13) Use common UI component 
* [12](https://github.com/hasii2011/pyfabricate/issues/12) Convert Settings Class to Dynamic Configuration 
* [11](https://github.com/hasii2011/pyfabricate/issues/11) Bug in setting .mypy Python Version 
* [10](https://github.com/hasii2011/pyfabricate/issues/10) Allow project name to not match module name 
* [9](https://github.com/hasii2011/pyfabricate/issues/9) Do not use pyenv 
* [8](https://github.com/hasii2011/pyfabricate/issues/8) Create helpful venv creation script 
* [6](https://github.com/hasii2011/pyfabricate/issues/6) Create an about dialog 
---------------------
