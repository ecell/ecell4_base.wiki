# GitHub
1. Update ecell4_base version in https://github.com/ecell/ecell4_base/blob/master/setup.py
1. New release https://github.com/ecell/ecell4_base/releases
1. Write release note based on pull request

# PyPI
1. Update cmake and gsl versions in https://github.com/ecell/manylinux-dockerimage/blob/master/Dockerfile with the latest conda-forge
1. Update boost version in https://github.com/ecell/ecell4_base/blob/master/.circleci/config.yml with the latest conda-forge
1. Check `pip install THE_CIRCLECI_ARTIFACT_PYTHONWHEEL` in Google Colab
1. twine upload the manylinux wheel

# conda-forge
1. Create new branch to https://github.com/ecell/ecell4_base-feedstock and checkout it.
1. Update meta.yaml and set version to new one and build:number: to 0.
1. Update version and set build:number: to 0 in https://github.com/ecell/ecell4_base-feedstock/blob/master/recipe/meta.yaml
1. [Rerender feedstocks](https://conda-forge.org/docs/maintainer/updating_pkgs.html#rerendering-feedstocks)
1. Send pull request to https://github.com/conda-forge/ecell4_base-feedstock/blob/master/recipe/meta.yaml


