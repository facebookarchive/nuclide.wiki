Using a new package from Nuclide requires adding the package to the dependencies section of package.json and then updating the shrinkwrap files. To update the shrinkwrap files:

First, globally install `npm3` using `npm -g install npm3`. `npm3` is a wrapper package around `npm@3` so you can have multiple versions of `npm` co-existing. Verify that you have the latest `npm@3` by running `npm3 -v` and checking https://github.com/npm/npm/releases.

```
  rm -rf node_modules
  rm -rf npm-shrinkwrap.*json
  set -e
  npm3 install --production
  npm3 shrinkwrap
  mv npm-shrinkwrap.json npm-shrinkwrap.production.json
  rm -rf node_modules
  NODE_ENV= npm3 install
  npm3 shrinkwrap --dev
```

If your generated shrinkwraps have:

* Missing "resolved" fields, then you have globally linked modules or a poisoned npm cache that is throwing it off. Remove any globally linked modules and clear your npm cache.

* A ton of new dependencies, then your new dependency has disturbed the deduping balance. Strategies for dealing with this include: Using older versions of deps, including transitive deps in the root `package.json` to force a particular dedupe order, and more. It really depends on the circumstances.