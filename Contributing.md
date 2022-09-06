Contributions to this repository are very welcome. If you are interested in contributing, feel free to contact me or create an issue in the [issue tracking system](https://github.com/rpreen/xcsf/issues). Alternatively, you may [fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) the project and submit a [pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork). All contributions must be made under the same license as the rest of the project: [GNU Public License v3](http://www.gnu.org/licenses/gpl-3.0). Ideally, new code would be accompanied with appropriate test cases and documented &mdash; but most importantly the code just needs to work and I'm happy to help assimilate/clean up any useful contribution.

Remember to:
1.    Add your `@author` at the top of each modified source file and update the date.
2.    Include a GPLv3 license at the top of any new files.
3.    Include a description of the changes in `CHANGELOG.md`
4.    Add your details to the `CITATION.cff`. 

*******************************************************************************

## Style Guides

Each data structure and function should be documented with [Doxygen comments](https://www.doxygen.nl/manual/docblocks.html). Please try to follow the general style of existing code by using [const-correctness](https://en.wikipedia.org/wiki/Const_(computer_programming)) and avoid typedefs to aid comprehension. Python code should be linted with [pylint](https://www.pylint.org); a perfect score is not necessary, but try to clean up as much as is reasonable. Python code should also be type checked with [mypy](https://github.com/python/mypy) and an [XCSF stub](Python-Library-Usage#Static-Type-Checking) is provided for this purpose. Yaml files should be linted with [yamllint](https://github.com/adrienverge/yamllint).

A [pre-commit](https://pre-commit.com) configuration [file](../tree/master/.pre-commit-config.yaml) is provided to automatically:
* Trim trailing whitespace and fix line endings;
* Check for spelling errors;
* Check and format JSON files;
* Check Yaml files;
* Format C/C++ with [clang-format](https://clang.llvm.org/docs/ClangFormat.html);
* Format CMakeLists with [cmake-format](https://github.com/cheshirekow/cmake_format);
* Check Python with [flake8](https://github.com/pycqa/flake8);
* Format Python with [black](https://github.com/psf/black);
* Upgrade Python syntax with [pyupgrade](https://github.com/asottile/pyupgrade).

Pre-commit can be setup as follows:

```
$ pip install pre-commit
```

Then to run on all files in the repository:

```
$ pre-commit run -a
```

To install as a hook that executes with every `git commit`:

```
$ pre-commit install
```

*******************************************************************************

## Version Numbering

Version number format: `MAJOR.MINOR.BUILD` - specified in `xcsf.h`, `CMakeLists.txt` and `setup.py`.

* Increment `BUILD` number for minor bug fixes and changes that do not break compatability with file saving/loading.
* Increment `MINOR` number for major bug fixes and changes that break compatability with file saving/loading.
* Criteria for incrementing the `MAJOR` number to be determined later.