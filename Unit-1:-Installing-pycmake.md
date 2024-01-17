# Introduction

This page will teach you the first steps to installing pycmake. For now, it is not available via `pip install pycmake`, but you can build the project and install.

## Installing via build module
### Dependencies:
* Python 3.10 or newer;
* latest setuptools package;
* latest build package.

#### 1st Step: Installing the necessary packages

Having Python 3.10 installed, run in pip:
```python
pip install setuptools build
```

#### 2nd Step: Cloning repository

Clone the repository with Git:
```
git clone "https://github.com/jppgmx/pycmake.git"
```

#### 3rd Step: Building with build package

Open the shell in the project root folder (where you have setup.py) and run:
```
python -m build
```

A `.tar.gz` file containing the package will be inside a folder called `dist`.

#### 4th Step: Installing pycmake with pip using the `.tar.gz` file
With the package created, run pip pointing to the `.tar.gz` file path.

*Windows*:
```
pip install C:\path\to\dist\pycmake-x.x.x.tar.gz
```
*Linux or other*:
The package is not yet available for Linux, it may be available soon.

The package will now be installed and ready to use.