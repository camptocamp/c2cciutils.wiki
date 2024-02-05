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

# The project environment we use

* [Renovate](https://docs.renovatebot.com/) To update the dependency.
* [Poetry](https://python-poetry.org) Python dependency management and packaging.
  * [dynamic versioning](https://pypi.org/project/poetry-dynamic-versioning/) to be able to publish on a tag.
  * [tweak dependencies version](https://pypi.org/project/poetry-plugin-tweak-dependencies-version/) to be able to pin the dependency (good for renovate) and publish a wider of supported range of required dependency.
  * [drop python upper constraint](https://pypi.org/project/poetry-plugin-drop-python-upper-constraint/)



