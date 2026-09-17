## Overview

Welcome to the DIBBs eCR Viewer!

At this time, the CDC only accepts contributions from members of the EpiTrax Consortium and other public health agencies. Before members from those organizations contribute, please read our [README](https://github.com/CDCgov/dibbs-ecr-viewer/blob/main/README.md), [eCR Viewer README](https://github.com/CDCgov/dibbs-ecr-viewer/blob/main/containers/ecr-viewer/README.md), and
[code-of-conduct](https://github.com/CDCgov/dibbs-ecr-viewer/blob/main/docs/code-of-conduct.md)
files, also found in this repository.

## Public domain

This project is in the public domain within the United States, and we waive copyright and
related rights in the work worldwide through the [CC0 1.0 Universal public domain dedication](https://creativecommons.org/publicdomain/zero/1.0/).
All contributions to this project will be released under the CC0 dedication. By
submitting a pull request or issue, you are agreeing to comply with this waiver
of copyright interest and acknowledge that you have no expectation of payment,
unless pursuant to an existing contract or agreement.

## Maintenance and community contributions

CDC will continue maintaining the eCR Viewer as a secure and usable open-source application. This includes:

- Reviewing pull requests from the EpiTrax consortium or other jurisdictions
- Continuing security scans and providing security patches
- Periodically updating critical components, including terminology and compatibility with changes to eCR CDA/HL7 standards

Pull requests must align with the project’s [Product Vision](https://github.com/CDCgov/dibbs-ecr-viewer#product-vision) and meet its security, quality, and maintainability requirements. This maintenance commitment does not guarantee that every proposed change will be accepted or establish a response-time commitment.

## Making code changes

### Coding your changes

As you code, please make sure you add proper comments, documentation, and unit tests. DIBBs adheres to strict quality guidelines. Please also ensure that you thoroughly test your changes on your local machine before submitting.

#### Commenting guidelines

Commenting is an important part of writing code other people can easily understand (including your future self!). While each developer has a unique style when it comes to writing comments, we have a few guidelines that govern the project, outlined below.

**Line-level comments**

Commenting brings the need to balance succinctness with verbosity, and clarity with maintainability. Sometimes striking this balance is more of an art than a science. In general, contributors should feel empowered to strike this balance as they see fit. However, in the interest of quality and consistency, we strive for a few principles when adding line-level comments:

- _Self-documenting code is best_: Use clear, descriptive, and precise names for modules, variables, and functions; write code that speaks for itself.
- _Consider refactoring_: Modularizing and other restructuring can lead to self-documenting code. Clear, cleanly structured code is better than adding comments to explain poorly written or confusing code.
- _Comments should add clarity_: Good comments can add information that can't be easily read or inferred, summarize functionality provided by a block of code, or add context to explain non-idiomatic code. Avoid restating information that's already in function-level comments, or can be easily obtained from within the code itself.

##### Python

**Function-level comments**

We use [Sphinx](https://www.sphinx-doc.org) to automatically generate html documentation for the library and rely heavily on function-level documentation to support the automatic generation. The [Sphinx Docstring](https://sphinx-rtd-tutorial.readthedocs.io/en/latest/docstrings.html) documentation describes the basic format that Sphinx requires. The following pieces are expected for all PHDI public functions:

```
"""
Basic description of how the function operates

:param myparam: Parameter descriptions for each function parameter.
...
:raises ExceptionType: Exception description for each raised exception.
"""
```

The `type` and `rtype` declarations are _not_ used, as they are inferred by Sphinx from the method signature. The `return` declarations are not used either. Any clarifying information about return value shouuld be placed in the basic description.

The [VS Code Extensions](#extensions) section below outlines how the autoDocstring extension can be used to streamline docstring creation in the VS Code IDE.

##### Typescript

**Function-level comments**

We use [JSDoc](https://jsdoc.app/) to automatically generate html documentation for the eCR Viewer and rely heavily on function-level documentation to support the automatic generation. The [JS Docstring](https://jsdoc.app/about-getting-started) documentation describes the basic format that JSDoc requires. The following pieces are expected for all exported functions:

```
/**
 * High level description of the function
 * @param <param name> - Description of param, defaults, etc..
 * @returns short description of what is returned
 */
```

While JSDoc supports other annotations, these are not typically used as they can be inferred from the function signature and body.

### How to set up your local environment to contribute to our code

#### Hardware

Supported hardware for DIBBs tools includes:

- Linux
- Windows 10/11
- Mac (Intel or Apple silicon)

#### Software

##### Overview

See the README of the container you are working on to find installation instructions.

<details><summary>Root project installation instructions - rarely used</summary>

1. Install [Python 3.13+](https://www.python.org/downloads/). Earlier versions aren't currently supported.
2. Install [pip](https://pip.pypa.io/en/stable/installation/). The python package installer is used to install poetry and other packages.
3. Install [poetry](https://python-poetry.org/docs/). This is the dependency manager and installer for the internal library.

First, in your python machine install, or virtual environment, install poetry:

```
pip install poetry
```

In your terminal, navigate to the root project directory and run `poetry install`

##### Testing

To perform unit tests on the SDK library code, navigate to the root project directory and run:

To run tests:

```
poetry run pytest
```

If you're running the SDK library in a virtual environment (in which you've run `poetry install` to install all dependencies), you can also simply activate the environment, navigate to `dibbs-ecr-viewer/tests/`, and run `pytest`.

Foundational libraries used for testing include:

- [pytest](https://docs.pytest.org/en/6.2.x/) - for easy unit testing

</details>

##### Evaluating code coverage

Python:

We use `coverage.py` to monitor our test suite's coverage of our code. To evaluate coverage, simply prepend `coverage run -m` before the command you typically use to run the tests (i.e., `coverage run -m pytest` if using the SDK from within a virtual environment). This generates a file `.coverage` in the `tests/` directory, which contains the results of the coverage run. To view a summary of these statistics, run `coverage report`.

You can also create an HTML-formatted and -tagged report by running `coverage html`, which creates a folder `htmlcov` inside the `tests/` directory. Opening the `index.html` file inside this directory will take you to a browser view of the coverage report and identify which (if any) code statements were not executed in the test run.

More information can be found in the documentation for [coverage](https://coverage.readthedocs.io/en/6.4.4/).

Typescript:

We use CodeCov to monitor our test suite's coverage of our code. On your PRs to the repo, a report will be generated which outlines the coverage of your PR.

##### Code coverage guidelines

We recognize there's a lot of human judgment when it comes to writing test cases. It's impossible to plan for every scenario in which a function might be used or think of every error that an input data type might cause. To ensure the repository is as robust as reasonably possible, we've developed the following principles around writing tests and code coverage.

1. **We strive for 85% repository coverage at all times.** There's no magic number when it comes to assessing coverage quality. A high coverage percentage doesn't actually guarantee high-quality testing, and focusing too much on getting a coverage number as close to 100% as possible could lead to a false sense of security as well as wasted time and effort. At the same time, it's important we ensure that our tools are tested in a robust way. A coverage statistic of 85% strikes a balance between fixating on the coverage percent and keeping tests robust and accountable.

2. **Any public-facing functions should include at least one test case.** If a user can call function, we want that function to have documented test coverage. Ideally, functions should have multiple tests (see below), but at a minimum, any public function should have at least one. For private or helper functions, discretion is given to the developer, but the principles below might suggest test cases for those, too.

3. **Broadly speaking, tests should address, at a minimum, three areas: the most-likely scenarios, the most complex scenarios, and the most painful failure scenarios.** It's not practical to write tests for every permutation of inputs and results, but we can anticipate the types of use cases that are most likely to come up. Ideally, a function should have one or more tests that demonstrate success and/or failure in its most common use-case(s). Additionally, functions that have complex interactions—whether with their parameters, internal logic, dependencies, etc.—should have tests addressing the robustness of that logic in the face of multiple settings or interactions (for example, a function which accepts 6 configurable parameters might have tests of that function with 4 or even 5 permutations of parameter settings). Finally, if a piece of code could generate a particularly painful result for a user if it were to break, that code should have tests in place around how those issues are handled.

The points above are our goals when it comes to testing and code coverage; they're principles we're always striving to uphold. Below, we've listed some of the more practical, actionable kinds of tests that stem from these principles. We believe that **specific tests should exist to cover, as much as possible, the following cases:**

- _Sucess and failure cases:_ Functions should have one or more tests showing that the function performs its intended job successfully, as well as one or more tests showing how the function handles a failure case or a case where processing isn't possible.
- _All input and output data types:_ Functions should have one or more tests showing, for each possible input or output data type, how the function performs when it receives or creates that data type.
- _Explicitly raised exceptions:_ If an exception is raised in the body code of a function, even if it's a conditional exception, one or more tests should exist showing that exception being raised.
- _Edge cases (within reason):_ If a function might deal with edge cases in its processing (an empty list or dictionary parameter, for example), one or more tests should exist showing how the function behaves under those conditions.

We recognize that overlap exists between these categories—for example, a test might validate both a failure case, an edge case, and an exception case by providing an empty dictionary as an input parameter. These points are intended as guidelines for the types of tests that should be written holistically to assess a function's robustness. How these principles are put into practical tests is up to the individual developer.

##### Extensions

The following VSCode extensions help streamline development in the IDE:

**Python**
The Python extension adds IntelliSense, linting, debugging, and other useful tools.

**autoDocstring**
This extension provides code snippet templates to generate initial docstring content automatically.

**Ruff**
Ruff is used to enforce Python style guides and to lint Python code

**XML**
XML Language support (useful when looking at/formatting eCRs)

**ESLint**
Enforce Typescript style guides and linting

**Jest**
Run Jest tests using VSCode's testing library panel or in line one at a time

**Markdown Preview Mermaid Support**
View mermaid diagrams when previewing markdown

##### VS Code Settings

The following VS Code settings help enforce team coding conventions

```
"autoDocstring.docstringFormat": "sphinx-notypes",
"editor.formatOnSave": true,
"editor.rulers": [ 88 ],
"[python]": { // Run Ruff on save to format and fix linter issues
    "editor.formatOnSave": true,
    "editor.codeActionsOnSave": {
      "source.fixAll": "explicit",
      "source.organizeImports": "explicit"
    },
    "editor.defaultFormatter": "charliermarsh.ruff"
    "ruff.organizeImports": false
  }
```

##### Pre-Commit Checks

`pre-commit` is used to enforce linting checks, format, and organize imports.

Make sure you have [pre-commit installed](https://pre-commit.com/#installation).

To run the pre-commit checks manually:

```
pre-commit run --all-files
```

### Submitting your changes

Once your changes and tests are ready to submit for review:

1. **Test your changes**

   Run the full local test suite to make sure that nothing is broken.

2. **Stay up to date with `main`**

   Update your local repository with the most recent code from the principal repository.

3. **Submit a PR**

   Push your local changes to your forked copy of the repository and [submit a PR](https://help.github.com/articles/using-pull-requests). In the PR, please follow the template provided.

 
See [Code Review Guidelines](https://github.com/CDCgov/dibbs-ecr-viewer/wiki/Code-Review-and-PR-Conventions) for more details on the code review process and expectations.


## Credit

This document is a mashup of contributor documents from the CDC, ElasticSearch, SimpleReport, and ReportStream.
