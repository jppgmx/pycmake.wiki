# Introduction
This page will describe how to use the configure command.

## Creating a simple CMake project
In this unit we will use a simple project that prints a Hello World. Let's create a project with the following structure:
```
.
└── HelloWorldCMake/
    ├── src/
    │   └── main.cpp
    └── CMakeLists.txt
```

Write a CMakeLists.txt similar to this:
```cmake
cmake_minimum_required(VERSION 3.10)

project(HelloWorldCMake)
add_executable(HelloWorld src/main.cpp)
```

Write the project entry point in main.cpp like this:
```c++
#include <iostream>

using std::cout;
using std::endl;

int main() {
    cout << "Hello World from CMake and pycmake!" << endl;
    return 0;
}
```
## Configuring with pycmake
Now we write our Python file configuring the project:
```python
import cmake

cmake.cminit()
instance = cmake.cmdefault()
```
This is the crucial part, you must instantiate it by passing the parameters within the constructor, and what are they? Then, the implemented command creates a unique name for the option, see below:
```
        'source_dir': Path to source dir. (default: '.')
        'build_dir': Path to build dir. (default: build)
        'generator': Specify a build system generator. (default: Ninja)

        'initial_cache': (Optional) Pre-load a script to populate the cache..
        'toolset_spec': (Optional) Toolset specification for the generator, if supported.
        'platform_name': (Optional) Specify platform name if supported by generator.
        'toolchain': (Optional) Specify the cross compiling toolchain file.
        'install_prefix': (Optional) Specify the installation directory.

        'variables': (Optional) A dictionary of variables to set.
        'remove_vars': (Optional) A dictionary of variables to unset. (Set value to None by default)
```
There are others that are not implemented, but can be added by CMakeRawCommandArgs. The CMakeConfigureCommand instantiation would look something like this:
```python
configure = cmake.CMakeConfigureCommand(
    source_dir='path/to/HelloWorldCMake',
    build_dir='path/to/my/build/directory',
    generator='Ninja', # It could be other generators too.
    # Since I'm specifying Ninja, I need to specify which compilers I will use.
    # Either specify the full path, or simply the name and add the compiler path via appendpaths.
    variables={ # -D option
        'CMAKE_C_COMPILER': 'gcc.exe', # I will compile with MSYS2, but I can use MSVC too.
        'CMAKE_CXX_COMPILER': 'g++.exe'
    }
)

# Adding gcc and g++ path.
instance.appendpaths(['C:\\msys64\\ucrt64\\bin'])
```

Now we will bring together all the code and make one:
```python
import cmake

cmake.cminit()
instance = cmake.cmdefault()

configure = cmake.CMakeConfigureCommand(
    source_dir='path/to/HelloWorldCMake',
    build_dir='path/to/my/build/directory',
    generator='Ninja',
    variables={
        'CMAKE_C_COMPILER': 'gcc.exe',
        'CMAKE_CXX_COMPILER': 'g++.exe'
    }
)

instance.appendpaths(['C:\\msys64\\ucrt64\\bin'])

# Suppressing developer warning messages.
instance.invoke(
    configure, 
    cmake.CMakeRawCommandArgs(['-Wno-dev'])
)
```

If everything goes well, the project will be configured, but... the output doesn't appear, what do I do? You can add a worker to listen to the process, let's use the one from the previous unit:
```python
class PrinterCMakeWorker(cmake.CMakeWorker):
    def onprocess(self, totallines: list[str], currentln: str):
        print(currentln, end='')

    def retcode(self, code: int):
        info(f'(CMake ended with code {code})')
        if code != 0:
            sys.exit(code)
```
And now:
```python
# ........
instance.appendpaths(['C:\\msys64\\ucrt64\\bin'])
instance.registerworker(PrinterCMakeWorker()) # <----------

# Suppressing developer warning messages.
instance.invoke(
# ........
```

In the next unit, we will see how to build and install the project.