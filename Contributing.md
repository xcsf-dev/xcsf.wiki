Contributions to this repository are very welcome. If you are interested in contributing, feel free to contact us or create an issue in the [issue tracking system](https://github.com/xcsf-dev/xcsf/issues). Alternatively, you may [fork](https://docs.github.com/en/github/getting-started-with-github/fork-a-repo) the project and submit a [pull request](https://docs.github.com/en/github/collaborating-with-issues-and-pull-requests/creating-a-pull-request-from-a-fork). All contributions must be made under the same license as the rest of the project: [GNU Public License v3](http://www.gnu.org/licenses/gpl-3.0). Ideally, new code would be accompanied with appropriate test cases and documented &mdash; but most importantly the code just needs to work and we are happy to help assimilate/clean up any useful contribution. Please also feel free to edit this wiki if you have any ideas for improvement.

Remember to:
1.    Add your `@author` at the top of each modified source file and update the date.
2.    Include a GPLv3 license at the top of any new files.
3.    Include a description of the changes in [`CHANGELOG.md`](../tree/master/CHANGELOG.md).
4.    Add your details to the [`CITATION.cff`](../tree/master/CITATION.cff).

*******************************************************************************

## Style Guides

Each data structure and function should be documented with [Doxygen comments](https://www.doxygen.nl/manual/docblocks.html). Please try to follow the general style of existing code.

A [pre-commit](https://pre-commit.com) configuration [file](../tree/master/.pre-commit-config.yaml) is provided to automatically:
* Trim trailing whitespace and fix line endings;
* Check for spelling errors;
* Check and format JSON files;
* Check Yaml files;
* Format C/C++ with [clang-format](https://clang.llvm.org/docs/ClangFormat.html);
* Format CMakeLists with [cmake-format](https://github.com/cheshirekow/cmake_format);
* Check and format Python with [Ruff](https://github.com/astral-sh/ruff);

Pre-commit/[prek](https://github.com/j178/prek) can be setup as follows:

Using [uv](https://docs.astral.sh/uv/):

```shell
$ uv tool install prek
```

However, you may prefer to use pip:

```shell
$ pip install prek
```

To run on all files locally:

```shell
$ prek run -a
```

Optionally, install as a git hook so it runs automatically on every commit:

```shell
$ prek install
```

Make any corrections and re-run before committing.