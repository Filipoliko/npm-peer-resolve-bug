# NPM Peer Resolve Bug

This repository demonstrates a bug with npm's optional peer dependency resolution.

## Explanation

The `packages/package-a` specifies dev dependency `undici-types@7.15.0`. It is referenced to via `workspaces` in the root `package.json` file.

The `publish/package-b` specifies optional peer dependency `undici-types@^6.0.0`. It is packed via `npm run build` command (which runs `npm pack publish/package-b/`) into `package-b-1.0.0.tgz` file in the root directory. The `.tgz` file is then referenced as a dev dependency in the root `package.json`.

## Reproduction Guide

1) `rm -r package-lock.json node_modules packages/*/node_modules` - Clean up any existing installations.
2) `npm run build` - Create `.tgz` files for all packages in publish directories.
3) `npm install` - Install all dependencies

Now we have invalid installation, since `undici-types@7.15.0` is installed in the root `node_modules` folder, but `package-b` specifies optional peer dependency `undici-types@^6.0.0`.

4) `npm ci` - **This fails due to invalid peer dependency.** This is unexpected, the previous `npm install` should create a valid `package-lock.json` file and install all dependencies correctly.

```
npm error code EUSAGE
npm error
npm error `npm ci` can only install packages when your package.json and package-lock.json or npm-shrinkwrap.json are in sync. Please update your lock file with `npm install` before continuing.
npm error
npm error Missing: undici-types@7.15.0 from lock file
npm error
npm error Clean install a project
npm error
npm error Usage:
npm error npm ci
npm error
npm error Options:
npm error [--install-strategy <hoisted|nested|shallow|linked>] [--legacy-bundling]
npm error [--global-style] [--omit <dev|optional|peer> [--omit <dev|optional|peer> ...]]
npm error [--include <prod|dev|optional|peer> [--include <prod|dev|optional|peer> ...]]
npm error [--strict-peer-deps] [--foreground-scripts] [--ignore-scripts] [--no-audit]
npm error [--no-bin-links] [--no-fund] [--dry-run]
npm error [-w|--workspace <workspace-name> [-w|--workspace <workspace-name> ...]]
npm error [--workspaces] [--include-workspace-root] [--install-links]
npm error
npm error aliases: clean-install, ic, install-clean, isntall-clean
npm error
npm error Run "npm help ci" for more info
npm error A complete log of this run can be found in: /Users/filip.satek/.npm/_logs/2025-09-03T08_42_31_490Z-debug-0.log
```

5) `npm install` - This will move `undici-types` dependency to `packages/package-a/node_modules` and makes the installation valid again.

6) `npm ci` - Works fine now.
