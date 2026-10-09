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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.


## AI version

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.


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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.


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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.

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
- Fore me: evaluate consequences of removing write access on ci, pull request and push, I probably should write a script that do and logs the actions with my personal GitHub tocken (gh),
- Fore me: reduce allowed actions of my gh command.
