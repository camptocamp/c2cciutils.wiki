## Introduction
C2C CI utils is built to be able to publish a project with the following structure:

Have stabilization branches named by default `<major>.<minor>`.
Have tag for the release named by default `<major>.<minor>.<patch>`.

With C2C CI utils, you can publish a python package and a Docker image from the same repository.

The default publishing is:

- Push on the `<major>.<minor>` branch will publish Docker images.
- Create the tag `<major>.<minor>.<patch>` will publish the Docker images, and the Python package.
- Push on a pull request will publish the Docker images with the pull request ID ad tag.
- Close a pull request will delete the related Docker images.
- Push on the `master` branch will publish the Docker images with the master tag (Publishing a python package is also possible).
- The version at the last line of the [`SECURITY.md`](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md) of the `master` branch will also be published using the `latest` tag,
  this will respect the `tags` present in the configuration.
- In the [`SECURITY.md`](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md) file of the `master` branch, we can also add a column `Alternate Tag` to publish the Docker images with another tag,
  this will respect the `tags` present in the configuration (only for Docker).

The Docker images are published on Docker Hub and GitHub Container Registry.

See also the publishing part of the [Configuration](https://github.com/camptocamp/c2cciutils/blob/master/config.md).

## CI integration

Add your project to the [Geo GHCI GitHub application](https://github.com/apps/geo-ghci-int) to manage the security:
- Trigger rebuild, then a dpkg version is updated.
- Update the dependency against the CVE.

> [!NOTE]
> Requires to be GitHub organization owner ot application owner, then ask for that on Slack to a GitHub owner like [sbrunner](https://camptocamp.slack.com/team/U4WQVV8JK) or on the channel `#c2c_support_github`.

Add your project in the global secrets named `CI_GPG_PRIVATE_KEY`and `GOPASS_CI_GITHUB_TOKEN`.

> [!NOTE]
> Requires to be GitHub organization owner, then ask for that on Slack to a GitHub owner like [sbrunner](https://camptocamp.slack.com/team/U4WQVV8JK) or on the channel `#c2c_support_github`.

Get the workflow [pull-request-automation.yaml](https://github.com/camptocamp/c2cciutils/blob/master/.github/workflows/pull-request-automation.yaml) to review automatically the CVE, dpkg and Renovate updates.

`c2cciutils` should be added in `ci/requirements.txt`.

You should create a `ci/dpkg-versions.yaml` file with `{}`:
```bash
echo {} > ci/dpkg-versions.yaml
git add ci/dpkg-versions.yaml
```

Add your Docker images in `ci/config.yaml` like:
```yaml
publish:
  docker:
    images:
      - name: camptocamp/project
```

You can use this workflow to integrate it in the CI

```yaml
env:
  HAS_SECRETS: ${{ secrets.HAS_SECRETS }}

jobs:
  main:
    ...
    steps:
      # Chechout
      - uses: actions/checkout@v4
        with:
          fetch-depth: 0

      # Get the secrets
      - uses: camptocamp/initialise-gopass-summon-action@v2
        with:
          ci-gpg-private-key: ${{secrets.CI_GPG_PRIVATE_KEY}}
          github-gopass-ci-token: ${{secrets.GOPASS_CI_GITHUB_TOKEN}}
          patterns: pypi docker
        if: env.HAS_SECRETS == 'HAS_SECRETS'

      # Install c2cciutils
      - run: echo "${HOME}/.local/bin" >> ${GITHUB_PATH}
      - run: python3 -m pip install --user --requirement=ci/requirements.txt

      ...

      # Publish
      - name: Publish
        run: c2cciutils-publish
        if: env.HAS_SECRETS == 'HAS_SECRETS'
```

> [!NOTE]
> The `ci/dpkg-versions.yaml` file is managed automatically, the only manual task to do is to remove old distributions wher we uses a new one.

## Run locally

You can run the publishing locally in dry-run mode:

```bash
GITHUB_REF=... c2cciutils-publish --dry-run ...
```

## Create version branch

When we create a new version branch, we should:
- Add a `backport <version>` label.
- Update the Renovate base branch.
- Update the [`SECURITY.md`](https://github.com/camptocamp/c2cciutils/wiki/SECURITY.md).
- Create the branch :-P

To create all of that, you can also run: `c2cciutils-version --version=<version> [--force]`

Note that didn't create a release

## Create a release

Just create a tag:
```bash
git tag <release>
git pus origin <tag>
```