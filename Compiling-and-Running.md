## Requirements

Stand-alone binary:
 
* [C11](https://en.wikipedia.org/wiki/C11_(C_standard_revision)) compliant compiler.
* [CMake](https://www.cmake.org "CMake") (>= 3.12)
* [OpenMP](https://www.openmp.org "OpenMP") (optional): supported by [GCC](https://gcc.gnu.org "GCC") and [Clang](https://clang.llvm.org "clang") with libomp.

Python library:
 
* All of the above for building the stand-alone executable.
* C++11 compliant compiler.
* [Python](https://www.python.org "Python") (>= 3)

*******************************************************************************

## Building

### Compiler Options

* `XCSF_MAIN=ON` : Build the stand-alone main executable (CMake default = ON)
* `XCSF_PYLIB=ON` : Build the Python library (CMake default = OFF)
* `PARALLEL=ON` : CPU parallelised matching, predicting, and updating with OpenMP (CMake default = ON)
* `ENABLE_TESTS=ON` : Build and execute unit tests (CMake default = OFF)
  
### Ubuntu

18.04 / 20.04

```
$ sudo apt install python3 python3-dev cmake
$ git clone --recurse-submodules https://github.com/rpreen/xcsf.git
$ cd xcsf/build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON ..
$ make
```

### OSX

XCode 10.1 + Clang

```
$ brew install libomp cmake python
$ git clone --recurse-submodules https://github.com/rpreen/xcsf.git
$ cd xcsf/build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON ..
$ make
```

### Windows

[MinGW64-gcc-8.1.0](http://mingw-w64.org) + [Python 3.6.6 x86-64](https://python.org/downloads/windows/)

Notes: use 64-bit versions for both Python and mingw. Tested with: python-3.6.6-amd64.exe and mingw-w64-install.exe (8.1.0; x86_64; posix; seh; 0). Some versions of Python have difficulties compiling. XCSF build should generate only a single warning regarding a redundant redeclaration of 'double round(double)'. This is an issue with Python and mingw having their own rounding functions, but this can safely be ignored. A simple method to get started is: Start -> MinGW-W64 project -> Run terminal -> change to the desired install location and enter the commands below. [Compilation should also be possible within an IDE such as Visual Studio or Eclipse.]

```
$ git clone --recurse-submodules https://github.com/rpreen/xcsf.git
$ cd xcsf\build
$ cmake -DCMAKE_BUILD_TYPE=Release -DXCSF_PYLIB=ON -DENABLE_TESTS=ON -G "MinGW Makefiles" ..
$ cmake --build . --config Release
```

### Documentation

[Doxygen](http://www.doxygen.nl/download.html) + [graphviz](https://www.graphviz.org/download/)

After running CMake:

```
$ make doc
```

Alternatively see: [XCSF documentation](https://rpreen.github.io/xcsf/).

### PyPI

Some experimental (meaning they probably don't work yet)
[wheels](https://pypi.org/project/xcsf/#files) are available within the 
[pip](https://pypi.org/project/xcsf/) package manager, as well as a source 
distribution. For GNU/Linux, some [manylinux](https://github.com/pypa/manylinux) 
binary distributions are available. A Windows 10 wheel is also available within 
pip, built with Python 3.6.

If installed in this way, the examples will need to be copied from the repository.

If this fails to build, see the instructions above.

```
$ pip3 install wheel
$ pip3 install xcsf
```

The GNU/Linux wheels were built as follows:

```
$ sudo docker pull quay.io/pypa/manylinux2014_x86_64
$ sudo docker run -it -v $(pwd):/io quay.io/pypa/manylinux2014_x86_64
$ yum install python3-devel
$ for PYBIN in /opt/python/*/bin; do "${PYBIN}/pip" wheel /io/ -w wheelhouse/; done
$ python3 -m pip install auditwheel
$ for WHEEL in wheelhouse/*; do auditwheel repair "${WHEEL}"; done
$ rm wheelhouse/*linux_x86_64.whl
```

*******************************************************************************

## Running

### Stand-alone

Default parameters are hard-coded. These are overridden by `default.ini` at runtime.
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

After building with CMake option: `-DXCSF_PYLIB=ON`

See the Python examples. For example, single-step reinforcement learning:

```
$ python3 xcsf/example_rmux.py
```

Note that many of the examples require a few other Python packages, which can be installed:

```
$ pip3 install numpy matplotlib tqdm sklearn
```

See [Python Library Usage](Python-Library-Usage) for more information.