## The project goals are

* Be able to publish from a commit on a branch or from a tag.
* Print useful information in the CI.
* Offer a tool to print the Docker (compose) logs.
* Have message well formatted for GitHub.
* Be able to audit the stabilization branch.
* Trigger a rebuild when a dpkg package is updated.

## The global environment goal

* Be well integrated with GitHub.
* Be able to publish from a commit on a branch or from a tag.
* Have the master branch with up-to-date dependency.
* Have the stabilization without any fixable CVE (in the dependency) (including the dpkg packages present in the Docker images).
* Have a changelog in the releases.
* Apply the patch updates on the stabilization branches.

## The project environment we use

* [Renovate](https://docs.renovatebot.com/) To update the dependency.
* [Poetry](https://python-poetry.org) Python dependency management and packaging.
  * [dynamic versioning](https://pypi.org/project/poetry-dynamic-versioning/) to be able to publish on a tag.
  * [tweak dependencies version](https://pypi.org/project/poetry-plugin-tweak-dependencies-version/) to be able to pin the dependency (good for Renovate) and publish a wider of supported range of required dependency.
  * [drop python upper constraint](https://pypi.org/project/poetry-plugin-drop-python-upper-constraint/).
* [pre-commit](https://pre-commit.com/index.html) to apply formation, fixes, code generation, quick checks.
  * [hooks](https://github.com/sbrunner/hooks) especially to update the copyright if you need it in all the files.
  * [example list for Python project](https://github.com/camptocamp/c2cciutils/blob/master/.pre-commit-config.yaml).
* [Snyk](https://snyk.io/) Security scanner, [SonarCloud](https://www.sonarsource.com/products/sonarcloud/) can also be used to find many types (security, bug, code style, ...) in the code, but he gets many false positives...

## Supported language

* Python.
* Docker.
* Helm.
* JavaScript (needs more work to provide a good support...).

## Snyk

With Snyk we:

* Monitor the code (send to the Snyk website).
* Monitor the published images  (send to the Snyk website).
* Audit the dependency, propose a pull request if possible, raise an error if there is some fixable CVE.
