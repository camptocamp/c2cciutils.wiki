## The project goals are

* Be able to publish from a commit on a branch or from a tag.
* Print useful information in the CI.
* Offer a tool to print the Docker (compose) and Kubernetes Pods logs.
* Have message well formatted for GitHub.
* Be able to audit the stabilization branch.
* Trigger a rebuild when a dpkg package is updated.
* Trigger the deployment (ArgoCD) repository when a Docker image is published.

## The global environment goal

* Be well integrated with GitHub.
* Be able to publish from a commit on a branch or from a tag.
* Have the master branch with up-to-date dependency.
* Have the stabilization without any fixable CVE (in the dependency) (including the dpkg packages present in the Docker images).
* Have a changelog in the releases.
* Apply the patch updates on the stabilization branches.
* Assure that the security fix are safely pushed in production.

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
* [Chart Releaser](https://github.com/helm/chart-releaser) to publish the HELM charts.
* [initialise-gopass-summon-action](https://github.com/camptocamp/initialise-gopass-summon-action/) GitHub action to instantiate Gopass the CI password store, and auto login to some sites (Docker hub, PyPI, NPM).
* [Prospector](https://pypi.org/project/prospector/) Used to run at one time Pylint, Mypy, Bandit, ...
  * [base](https://pypi.org/project/prospector-profile-utils/).
  * [duplicated](https://pypi.org/project/prospector-profile-duplicated/) Remove duplicated checks with Black, isort or internal.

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

## Project shape

Major managed projects are "application" projects with one master branch and some stabilization branches (supported released versions).

Some managed projects are "project" projects with e.g. one `int` and one `prod` branches.

We consider the pull requests as the features branch, and a Docker image will be published with the pull request number.

## Publish strategy

By default, the Docker images will be published on the pull request, the stabilization branches, the tags.

By default, the Python and HELM packages will be published only on the tags.

## Secrets

If `gopass` is not present, the required secrets are got from the `GITHUB_TOKEN` and `SNYK_TOKEN`.

`c2cciutils` will not manage the login to the Docker registries, to PyPI and to NPM, this can be done by `initialise-gopass-summon-action` or it should be done manually.


