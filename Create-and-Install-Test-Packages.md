If you would like to test a pre-production build of Skeleton, please follow the instructions below. This will create a tarball '.tgz' file (a bundled file, like a .zip), which can then be installed locally within a test project. This allows you to bypass installing the Skeleton package from the remote NPM repository.

**IMPORTANT: THIS SHOULD NOT BE USE IN A PRODUCTION ENVIRONMENT.**

## Create a Package:

This will create a `.tgz` file.

1. First, ensure you've pulled down all changes and are running the `dev` branch. Do not skip this step.
2. Run `npm run package` to create a local `/package` directory
3. Run `cd package` to move into the package directory
4. Run `npm pack` to generate the `.tgz` file
5. Run `cd ..` to move back to your root directory
6. The `.tgz` file can be found via your file browser in the `/package` directory

## Install a Tarball Package

> NOTE: make sure your `.tgz` file is ready, per above, and follow the standard install instructions found on the `dev` branch of the documentation site. This ensures everything is update and in-sync with the new package you're about to install.

When you're prompted to install the Skeleton Package (via NPM install), instead do the following:

1. Drop the `.tgz` file in the root of your project.
2. In your terminal, run `npm install {nameOfTarballPackage}.tgz --save-dev` (TIP: use TAB key to autocomplete this name)
3. You'll note your `package.json` will list this version of the package installed as a depdency
4. Continue with other setup and install instructions for Skeleton for your framework for choice.

## Uninstall Tarball Package

If you're done testing and want to switch back to the production version of the package, do the following:

1. Run `npm uninstall {tarballPackage}` (TIP: use TAB key to autocomplete this name)
2. Install the production package using the production documentation instructions via `npm install ...`