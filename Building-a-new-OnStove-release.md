# Steps to build the package locally:
1. `cd` to the folder where you have the recipe and run : `conda-build -c conda-forge .`
1. After the build succeeds, copy the `noarch` folder created with your package found inside the `conda-bld` folder of your miniconda3 installation. Then you can install the package with: `conda create -n onstove-test -c conda-forge -c ./noarch onstove`
1. If there are problems with the build, you can purge it with: `conda build purge` or `conda build purge-all`
1. If you still have problems, clear all the build packages and tarballs with: `conda clean --packages --tarballs`

# Steps to follow to publish in conda-forge (found [here](https://conda-forge.org/docs/maintainer/adding_pkgs.html)):

1. After having the recipe ready, and making the release in GitHub, download the tar.gz file and get the sha256 with: `curl -sL https://github.com/Open-Source-Spatial-Clean-Cooking-Tool/OnStove/archive/refs/tags/v0.1.5.tar.gz | openssl sha256`, update the recipe.
1. Fork and clone the [staged-recipes](https://github.com/conda-forge/staged-recipes) repository from GitHub.
1. Checkout a new branch from the staged-recipes main branch.
1. Through CLI, cd inside the ‘staged-recipes/recipes’ directory.
1. Within your forked copy, create a new folder in the recipes folder for your package (...staged-recipes/recipes/onstove)
1. Copy the meta.yaml file into ...staged-recipes/recipes/onstove/meta.yaml. Please leave the example directory unchanged!
1. Send the PR and wait for feedback.
1. Once the PR pass all checks, write @conda-forge-admin, please ping team so the bot pings the conda-forge team.

## A checklist to keep in mind:

* Ensure that the license and license family descriptors (optional) have the right case and that the license is correct. Note that case sensitive inputs are required (e.g. Apache-2.0 rather than APACHE 2.0). Using SPDX identifiers for license field is recommended. (see [SPDX Identifiers and Expressions](https://conda-forge.org/docs/maintainer/adding_pkgs.html#spdx))
* Ensure that you have included a license file if your license requires one – most do. (see [here](https://github.com/conda-forge/staged-recipes/blob/a504af81c05491bf7b0b018b2fa1efe64767985c/recipes/example/meta.yaml#L52-L55))
* In case your project has tests included, you need to decide if these tests should be executed while building the conda-forge feedstock.
* Make sure that all tests pass successfully at least on your development machine.
* Recommended: run the test locally on your source code to ensure the recipe works locally (see [Running tests locally for staged recipes](https://conda-forge.org/docs/maintainer/adding_pkgs.html#staging-test-locally)).
* Make sure that your changes do not interfere with other recipes that are in the recipes folder (e.g. the example recipe).