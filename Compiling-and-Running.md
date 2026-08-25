## Python Package Index

[![PyPI package](https://img.shields.io/pypi/v/xcsf.svg)](https://pypi.org/project/xcsf)
[![Python versions](https://img.shields.io/pypi/pyversions/xcsf.svg)](https://pypi.org/project/xcsf)

Some compiled [wheels](https://peps.python.org/pep-0427/) are available within 
the [pip](https://pypi.org) package manager, as well as a source distribution.

```
$ pip install xcsf
```

If installed in this way, the [examples](../tree/master/python) and [notebooks](../tree/master/python/notebooks)
will need to be copied from the repository. 

If this fails to work, see the instructions below.

*******************************************************************************

## Building

### Requirements

Stand-alone binary:
 
* [C11](https://en.wikipedia.org/wiki/C11_(C_standard_revision)) compliant compiler.
* [CMake](https://www.cmake.org "CMake") (>= 3.12)
* [OpenMP](https://www.openmp.org "OpenMP") (optional): supported by [GCC](https://gcc.gnu.org "GCC") and [Clang](https://clang.llvm.org "clang") with libomp.

Python library:
 
* All of the above for building the stand-alone executable.
* C++11 compliant compiler.
* [Python](https://www.python.org "Python") (>= 3.10)

### Compiler Options

* `XCSF_MAIN=ON` : Build the stand-alone main executable (CMake default = ON)
* `XCSF_PYLIB=ON` : Build the Python library (CMake default = OFF)
* `PARALLEL=ON` : CPU parallelised matching, predicting, and updating with OpenMP (CMake default = ON)
* `ENABLE_TESTS=ON` : Build and execute unit tests (CMake default = OFF)
* `PYTEST=ON` : Execute Python tests within a virtual environment (CMake default = OFF)
* `NATIVE_OPT=ON` : Optimise for the native system architecture (CMake default = ON)
* `SANITIZE=ON` : Enable [AddressSanitizer](https://github.com/google/sanitizers/wiki/AddressSanitizer) and [UndefinedBehaviorSanitizer](https://clang.llvm.org/docs/UndefinedBehaviorSanitizer.html) - compile as Debug (CMake default = OFF)
  
### Ubuntu

```
$ sudo apt install python3 python3-dev cmake
$ git clone --recurse-submodules https://github.com/xcsf-dev/xcsf.git
$ cd xcsf/build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON -DPYTEST=ON ..
$ make
```

### macOS

```
$ brew install libomp cmake python
$ git clone --recurse-submodules https://github.com/xcsf-dev/xcsf.git
$ cd xcsf/build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON -DPYTEST=ON ..
$ make
```

For AppleClang, the path to OpenMP may need to be set. For example:
```
export OpenMP_ROOT=$(brew --prefix)/opt/libomp
export LDFLAGS="$LDFLAGS -L${OpenMP_ROOT}/lib"
```

Note: Try GCC if having problems with AppleClang and OpenMP.

### Windows

[Git](https://git-scm.com/downloads) + [CMake](https://cmake.org/download/) + [MinGW64-gcc-8.1.0](https://www.mingw-w64.org/downloads/) + [Python 3.10.0 x86-64](https://python.org/downloads/windows/)

Notes: use 64-bit versions for both Python and mingw. Tested with: `python-3.10.0-amd64.exe` and `mingw-w64-install.exe` (8.1.0; x86_64; posix; seh; 0). A simple method to get started is: Start &rarr; MinGW-W64 project &rarr; Run terminal &rarr; change to the desired install location and enter the commands below. [Compilation should also be possible within an IDE such as Visual Studio or Eclipse.]

```
$ git clone --recurse-submodules https://github.com/xcsf-dev/xcsf.git
$ cd xcsf\build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON -DPYTEST=ON -G "MinGW Makefiles" ..
$ cmake --build . --config Release
```

### Documentation

[Doxygen](http://www.doxygen.nl/download.html) + [graphviz](https://www.graphviz.org/download/)

After running CMake:

```
$ make doc
```

Alternatively see: [XCSF documentation](https://xcsf-dev.github.io/xcsf/).

*******************************************************************************

## Running

### Stand-alone

Default parameters are hard-coded. These are overridden by `default.json` at runtime.
The JSON configuration file follows a similar structure to the [Python library](Python-Library-Usage).
Currently there are 3 built-in problem environments: {csv, mp, maze}.

Example real-multiplexer classification:

```
$ ./xcsf/main mp 6
```

Example discrete mazes:

```
$ ./xcsf/main maze ../env/maze/maze4.txt
```

Example regression: learning `env/csv/sine_3var_train.csv` and testing `env/csv/sine_3var_test.csv`

```
$ ./xcsf/main csv ../env/csv/sine_3var
```

### Python

After building with CMake option: `-DXCSF_PYLIB=ON -DPYTEST=ON`

CMake will create a virtual environment named `venv` for running the Python tests, which you can use to install the extra dependencies to run the examples and simply run the scripts from the build directory. For example, from `build/`:

```shell
source venv/bin/activate
pip install matplotlib tqdm
python example_rmux.py
```

See the Python [examples](../tree/master/python) and [notebooks](../tree/master/python/notebooks).

Note that many of the examples require a few other Python packages, which can be installed:

```
$ pip install numpy matplotlib pandas tqdm scikit-learn gymnasium[classic-control]
```

See [Python Library Usage](Python-Library-Usage) for more information.