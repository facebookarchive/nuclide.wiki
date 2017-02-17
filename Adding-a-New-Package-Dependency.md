Using a new package from Nuclide requires adding the package to the dependencies section of package.json and then updating the shrinkwrap files. To update the shrinkwrap files:

First, globally install `npm4` using `npm -g install npm4`. `npm4` is a wrapper package around `npm@4` so you can have multiple versions of `npm` co-existing. Verify that you have the latest `npm@4` by running `npm4 -v` and checking https://github.com/npm/npm/releases.

```
  rm -rf node_modules
  rm -rf npm-shrinkwrap.*json
  set -e
  npm4 install --production
  npm4 shrinkwrap
  mv npm-shrinkwrap.json npm-shrinkwrap.production.json
  rm -rf node_modules
  NODE_ENV= npm4 install
  npm4 shrinkwrap --dev
```

If your generated shrinkwraps have:

* Missing "resolved" fields, then you have globally linked modules or a poisoned npm cache that is throwing it off. Remove any globally linked modules and clear your npm cache.

* A ton of new dependencies, then your new dependency has disturbed the deduping balance. Strategies for dealing with this include: Using older versions of deps, including transitive deps in the root `package.json` to force a particular dedupe order, and more. It really depends on the circumstances.