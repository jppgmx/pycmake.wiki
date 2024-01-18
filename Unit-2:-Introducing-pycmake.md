# Introduction
This page will describe how to set up a CMake project and how the project logic works.

## Initialization
Once installed, you can import the project using:
```python
import cmake
```
The package offers several types, be it commands and values. There are two functions used at startup: `cminit` and `cmdefault`.
### `cminit(options: cmake.CMakeInitializeOptions)`
This function searches for CMake within the `PATH` variable, or can be searched through the path defined in `cmakepath` in the options. If you want to debug the package, you can use `enablelogging` and specify a log file in the `logfile`, by default logging is disabled and the file name is `pycmake.log`.

### `cmdefault()`
Once successfully initialized, `cmdefault` returns a global instance representing CMake, which contains the executable path, version and a capture of the environment variables.

### Example
```python
import cmake

cmake.cminit(
    cmake.CMakeInitalizeOptions(
        enablelogging=True,
        logfile='build.log',
        cmakepath='path/to/cmake/dir'
    )
)
# or simply cmake.cminit()

instance = cmake.cmdefault()
```

## Scope Objects
Scope objects are variables within the instance that are used to provide extra information such as paths to `PATH` and environment variables and after a call to the `invoke` method, they are reset.
* To insert paths to PATH, use `appendpaths`;
* To insert environment variables, use `append_envs_variables`.

### Example
```python
instance.appendpaths(['path/to/foo/compiler', 'path/to/bar/lib', ...])
instance.append_env_variables(
    {
        'FOOVAR': 'bar',
        'OTHER': 'VAR',
        ....
    }
)
```

There are also workers, which we will see in the next topic.
## Workers
Workers are instance listeners and considered a scope object, they can be registered by `registerworker`, they need to be implemented:

### `onprocess(totallines, currentln)`
Gets all lines already read from the process and the current line.

### `retcode(code)`
Gets the process exit code.

### Example
```python
class PrinterCMakeWorker(cmake.CMakeWorker):
    def onprocess(self, totallines: list[str], currentln: str):
        print(currentln, end='')

    def retcode(self, code: int):
        info(f'(CMake ended with code {code})')
        if code != 0:
            sys.exit(code)


instance.registerworker(PrinterCMakeWorker())
```

## Commands
Commands are basically actions that are done in cmake such as configure, build and install. In the constructor of each implemented command, they receive a dictionary containing the options defined in the implemented class. If a certain option was not defined, it is possible to pass it through `CMakeRawCommandArgs`.

In the next unit, we will see how to use one of these commands: `CMakeConfigureCommand`.