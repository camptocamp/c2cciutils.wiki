All the work is done on default and all stabilisation branches.

- Migrate publishing from [c2cciutils-publish](https://github.com/camptocamp/c2cciutils) to [tag-publish](https://github.com/camptocamp/tag-publish/) to be able to use OIDC publishing ([example](https://github.com/camptocamp/c2cgeoportal/pull/13395/)).
- Remove publishing on Docker Hub (that didn't support OIDC Publishing) everywhere except for [docker-mapserver](https://github.com/camptocamp/docker-mapserver) and [docker-qgis-server](https://github.com/camptocamp/docker-qgis-server).
- Remove rebuild workflow except on GeoMapFish instance projects.
- Remove the npm and pypi secret in gc/ci Gopass.
- Remove many repository that didn't need the GitHub organisation secrets.
- Rotate the Docker Hub token in Gopass and change the user password.
- Remove the snyk secret in [gc/ci](https://github.com/camptocamp/geospatial-ci-pass) Gopass.
- Create a separate Docker hub token, put it in gopass projects store, and sync it with ArgoCD ([short description](https://github.com/camptocamp/argocd-gs-gmf-apps/wiki/Add-new-GeoMapFish-project#ask-for-the-namespaces)), see [ugsp commit](https://github.com/camptocamp/argocd-gs-ugsp-apps/commit/8028d804acdcec0e5ec2b07dbcb1e2d3322d55c6).
- Enable release immutability on all projects where it's possible.
- Create a separate GitHub token, put it in Gopass projects store, and sync it with ArgoCD.
- Rotate the GitHub token, update in it the [GitHub organisation secrets](https://github.com/organizations/camptocamp/settings/secrets/actions), and in Gopass, and in ArgoCD.

Know issue:
- Publish the int-2-* and prod-2-* branches, [workaround](https://github.com/camptocamp/geogr_ugsp/commit/c08149ae719e9cedc0b32f8794da2cb89432f868).

TODO next:
- Publish in a separate job to have less permission in the GitHub token present in build, [prototype](https://github.com/camptocamp/docker-tinyows/pull/431), don't miss tu update the protections rules.
- Completely remove the [initialise-gopass-summon-action](https://github.com/camptocamp/initialise-gopass-summon-action/) usage and archive it.
- Completely remove the [gs/ci](https://github.com/camptocamp/geospatial-ci-pass) secret store.
  - found a solution for Chromatic (Project GitHub secret (ngeo) ), 
  - DockerHub ([GitHub organisation secret](https://github.com/organizations/camptocamp/settings/secrets/actions)) and move the user name and password to the [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store, 
  - large-secret-passphrase (move it in [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store, use one per project?),
  - Transifex (mode then in [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store, ans also in Project GitHub secret (ngeo and c2cgeoportl) )
- Analyse the project that Use the [GitHub organisation secret](https://github.com/organizations/camptocamp/settings/secrets/actions).
- Completely remove the [initialise-gopass-summon-action](https://github.com/camptocamp/initialise-gopass-summon-action/) usage and archive it.
- Archive and remove all access to [gs/ci](https://github.com/camptocamp/geospatial-ci-pass) password store,
- Rework on cross repository notification (should pass throw ghci),
- GeoMapFish demo upgrade procedure shouldn't use the bot user anymore,
- ghci should copy tags on backport,
- Many token attached the the bot account: [c2c-bot-gis-ci-2)](https://github.com/c2c-bot-gis-ci-2),
- Use an organization fine gran token in argocd instead of a got account token to pull the private images in ArgoCD, 
- Fix https://sonarcloud.io/project/issues?id=camptocamp_c2cgeoportal&open=AaEgolBCthfJMXOdr7jD&pullRequest=13410&s=IMPACT_RANK (Ne pas utiliser `${{ github.event.pull_request.title }}` dans les workflow)
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub token (gh),
- Fore me: reduce allowed actions of my gh command.


## AI version
All the work is done on default and all stabilisation branches.

- Migrate publishing from [c2cciutils-publish](https://github.com/camptocamp/c2cciutils) to [tag-publish](https://github.com/camptocamp/tag-publish/) to be able to use OIDC publishing (examples: [c2cgeoportal 2.9](https://github.com/camptocamp/c2cgeoportal/pull/13394), [geogr_ugsp master](https://github.com/camptocamp/geogr_ugsp/pull/429)).
- Harden `tag-publish` along the migration: split the dependencies into extras per publish type to reduce the attack surface ([#226](https://github.com/camptocamp/tag-publish/pull/226)), require Python 3.11 ([#227](https://github.com/camptocamp/tag-publish/pull/227)), support the Ubuntu 18.04 images in the dpkg audit ([#231](https://github.com/camptocamp/tag-publish/pull/231), [#234](https://github.com/camptocamp/tag-publish/pull/234)), publish the Helm charts on OCI ([#232](https://github.com/camptocamp/tag-publish/pull/232)), ask the PyPI OIDC token only for the group that really publishes ([#235](https://github.com/camptocamp/tag-publish/pull/235)).
- Remove publishing on Docker Hub (that didn't support OIDC Publishing) everywhere except for [docker-mapserver](https://github.com/camptocamp/docker-mapserver), [docker-qgis-server](https://github.com/camptocamp/docker-qgis-server) and [mapfish-print](https://github.com/mapfish/mapfish-print) (still `github_oidc_login: false` with a Docker Hub token).
- Remove rebuild workflow except on GeoMapFish instance projects.
- Remove the personal access token from the workflows: the l10n pull requests are created by ghci ([c2cgeoportal scaffold](https://github.com/camptocamp/c2cgeoportal/pull/13392), [demo_geomapfish](https://github.com/camptocamp/demo_geomapfish/pull/3008), [geogr_ugsp](https://github.com/camptocamp/geogr_ugsp/pull/434), [epfl_authgeoportail](https://github.com/camptocamp/epfl_authgeoportail/pull/1564), [alphageo_geomapfish](https://github.com/camptocamp/alphageo_geomapfish/pull/267), [pronatura_geoportal](https://github.com/camptocamp/pronatura_geoportal/pull/139), [geocommunes_c2cgeoportal](https://github.com/camptocamp/geocommunes_c2cgeoportal/pull/1217)), the upgrade workflows use `GITHUB_TOKEN` ([demo_geomapfish](https://github.com/camptocamp/demo_geomapfish/pull/3009)) and the public scripts submodule is checked out with the default token ([argocd-gs-gmf-apps](https://github.com/camptocamp/argocd-gs-gmf-apps/pull/20496)).
- ghci applies the patch artifacts on the branch they ask for and reuses the open patch pull request ([github-app-geo-project](https://github.com/camptocamp/github-app-geo-project/pull/1517)).
- Pin the abandoned `initialise-gopass-summon-action` to a known good commit on the repositories that still use it, waiting for its complete removal ([docker-mapserver](https://github.com/camptocamp/docker-mapserver/pull/1832), [c2cgeoportal](https://github.com/camptocamp/c2cgeoportal/pull/13378)).
- The dpkg versions lists are bootstrapped and then maintained by the ghci audit pull requests, the artifact upload was dropped ([bootstrap example](https://github.com/mapfish/mapfish-print/pull/4420)).
- Add the `uv-lock` and `uv-pylock` pre-commit hooks to generate the uv and PEP 751 lock files ([sbrunner/hooks](https://github.com/sbrunner/hooks/pull/428)) and fix `run-in-dir` that only passed the last `-a` argument (it also fixes `npm-lock` that was losing `--package-lock-only`).
- Remove the npm and pypi secret in gc/ci Gopass.
- Remove many repository that didn't need the GitHub organisation secrets.
- Rotate the Docker Hub token in Gopass and change the user password.
- Remove the snyk secret in [gc/ci](https://github.com/camptocamp/geospatial-ci-pass) Gopass.
- Create a separate Docker hub token, put it in gopass projects store, and sync it with ArgoCD ([short description](https://github.com/camptocamp/argocd-gs-gmf-apps/wiki/Add-new-GeoMapFish-project#ask-for-the-namespaces)), see [ugsp commit](https://github.com/camptocamp/argocd-gs-ugsp-apps/commit/8028d804acdcec0e5ec2b07dbcb1e2d3322d55c6).
- Enable release immutability on all projects where it's possible, and create the releases with their assets in a single command to be compatible with it ([mapfish-print master](https://github.com/mapfish/mapfish-print/pull/4416), [4.0](https://github.com/mapfish/mapfish-print/pull/4417)).
- Create a separate GitHub token, put it in Gopass projects store, and sync it with ArgoCD.
- Rotate the GitHub token, update in it the [GitHub organisation secrets](https://github.com/organizations/camptocamp/settings/secrets/actions), and in Gopass, and in ArgoCD.
- Transifex: put the branch in the resource name to bypass the branch limitation ([ngeo](https://github.com/camptocamp/ngeo/pull/10231)).


Known issues:
- Publish the int-2-* and prod-2-* branches, [workaround](https://github.com/camptocamp/geogr_ugsp/commit/c08149ae719e9cedc0b32f8794da2cb89432f868).
- The code search still reports `c2cciutils-publish` (and so the Docker Hub publishing and the gopass action) on some default branches: [docker-geowebcache](https://github.com/camptocamp/docker-geowebcache), [docker-swisstopo-light-basemap](https://github.com/camptocamp/docker-swisstopo-light-basemap), the c2cgeoportal `ngeo-*.yaml` and `rebuild-*.yaml` workflows (rebuild removal in [c2cgeoportal#13401](https://github.com/camptocamp/c2cgeoportal/pull/13401)), [epfl_authgeoportail](https://github.com/camptocamp/epfl_authgeoportail), [python-geoservercloud](https://github.com/camptocamp/python-geoservercloud), [helm-apache](https://github.com/camptocamp/helm-apache) and the GeoMapFish instance projects (aeroportdelyon_sig, aprona_websig, baselstadt_mapbs, cagc_c2cgeoportal, cartoriviera_geomapfish, fl_geoportal, gr_webmap, jura_c2cgeoportal, lausanne_mapfish, metron_gmf, morges_geomapfish, pully_geomapfish, stpierre_c2cgeoportal, tadao_c2cgeoportal, travys_geomapfish, yverdon_c2cgeoportal). The code search only indexes the default branches, the stabilisation branches may also still contain some occurrences.
- The `CONST_create_template/` copies present in the project repositories still contain `c2cciutils-publish` and the gopass action, only the [camptocamp/c2c.template](https://github.com/camptocamp/c2c.template) source is migrated.
- `nyon_geomapfish` can't be migrated, we don't have the write access to the repository.
- SonarCloud reports a `yaml:S2068` false positive (hard-coded credential) on `.github/dpkg-versions.yaml` because the Debian package names like `passwd` or `token` look like credentials, the file must be excluded from the analysis ([c2cgeoportal](https://github.com/camptocamp/c2cgeoportal/pull/13398)).
- `security-md` requires `markdown-table`, published as source distribution only, so `--only-binary=:all:` must be relaxed with `--no-binary=markdown-table` to install tag-publish ([c2cgeoportal](https://github.com/camptocamp/c2cgeoportal/pull/13396)).


TODO next:
- Publish in a separate job to have less permission in the GitHub token present in build, [prototype](https://github.com/camptocamp/docker-tinyows/pull/431), don't miss to update the protection rules. The prototype must be re-aligned with the merged hooks: only `uv-lock` and `uv-pylock` were kept, `uv-pip-compile` was removed and [gs-renovate-config-preset#148](https://github.com/camptocamp/gs-renovate-config-preset/pull/148) was closed, so the way the publishing requirements are locked and updated must be decided.
- Merge and release the pending pull requests: [tag-publish#235](https://github.com/camptocamp/tag-publish/pull/235), the mapfish-print ones ([3.30](https://github.com/mapfish/mapfish-print/pull/4413), [3.31](https://github.com/mapfish/mapfish-print/pull/4412), [4.0](https://github.com/mapfish/mapfish-print/pull/4415), [master rebuild removal](https://github.com/mapfish/mapfish-print/pull/4414), [3.30 release immutability](https://github.com/mapfish/mapfish-print/pull/4419), [3.31](https://github.com/mapfish/mapfish-print/pull/4418), [4.0](https://github.com/mapfish/mapfish-print/pull/4417), [dpkg bootstrap](https://github.com/mapfish/mapfish-print/pull/4420)), [c2cgeoportal 2.8](https://github.com/camptocamp/c2cgeoportal/pull/13395) (CI red: dpkg bootstrap and PyPI trusted publisher), [docker-qgis-server 4.0-gdal3.13 rebuild removal](https://github.com/camptocamp/docker-qgis-server/pull/2293), the [docker-mapserver dpkg bootstraps](https://github.com/camptocamp/docker-mapserver/pull/1858), the [pullymorges_dpfe dpkg audits](https://github.com/camptocamp/pullymorges_dpfe/pull/1206) and the [demo_geomapfish prod-2-10 upgrades](https://github.com/camptocamp/demo_geomapfish/pull/3016).
- Migrate the remaining repositories listed in the known issues, including the `CONST_create_template` copies.
- Completely remove the [initialise-gopass-summon-action](https://github.com/camptocamp/initialise-gopass-summon-action/) usage and archive it.
- Completely remove the [gs/ci](https://github.com/camptocamp/geospatial-ci-pass) secret store.
  - found a solution for Chromatic (Project GitHub secret (ngeo)),
  - DockerHub ([GitHub organisation secret](https://github.com/organizations/camptocamp/settings/secrets/actions)) and move the user name and password to the [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store,
  - large-secret-passphrase (move it in [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store, use one per project?),
  - Transifex (move them in [gs/project](https://github.com/camptocamp/geospatial-projects-pass) secret store, and also in Project GitHub secret (ngeo and c2cgeoportal)).
- Analyse the projects that use the [GitHub organisation secret](https://github.com/organizations/camptocamp/settings/secrets/actions).
- Archive and remove all access to [gs/ci](https://github.com/camptocamp/geospatial-ci-pass) password store.
- Rework on cross repository notification (should pass through ghci).
- GeoMapFish demo upgrade procedure shouldn't use the bot user anymore.
- ghci should copy the tags on backport.
- Many tokens are attached to the bot account: [c2c-bot-gis-ci-2](https://github.com/c2c-bot-gis-ci-2).
- For me: evaluate the consequences of removing the write access on ci, pull request and push, I probably should write a script that performs and logs the actions with my personal GitHub token (gh).
- For me: reduce the allowed actions of my gh command.