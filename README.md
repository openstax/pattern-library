# OpenStax Pattern Library

[![build status][travis-image]][travis-url]
[![dependency status][dependency-image]][dependency-url]
[![dev dependency status][dev-dependency-image]][dev-dependency-url]
[![code coverage][coverage-image]][coverage-url]


This package consists primarily of SASS specification files in the `core/pattern-library`
directory.

You can build a demo file which will appear in the `styleguide` directory like so:

```
script/setup  
script/build
```

The files of interest in using the library are
 - `headers.scss`, which you can `@import` to make mixins and placeholders available for use
 - `elements.scss`, which applies those stylings to particular classes and element types

 The visual reference for the Pattern Library is [here](https://sketchviewer.com/sketches/59766aabb57e8900114c89ce/latest/)
 The documentation with kss examples is [here](https://packages.cnx.org/pattern-library/latest/)


## Installing

From the GitHub Packages registry, with `@openstax:registry=https://npm.pkg.github.com` in `.npmrc`:

```json
"dependencies": {
  "@openstax/pattern-library": "^1.6.0"
}
```

Or from a git tag, which needs no registry setup: `"pattern-library": "openstax/pattern-library#semver:^1.6.0"`.

## Releasing

There is no automated release. Versions are cut by hand.

1. Bump `version` in both `package.json` and `pattern-library.gemspec`, and merge to `master`.
2. From an up to date `master`, run `npm publish`. Publishing needs a GitHub token with `write:packages`
   in `~/.npmrc` for `https://npm.pkg.github.com`. A version can only be published once.
3. Create a GitHub Release from `master` tagged with the version, no `v` prefix (for example `1.6.0`),
   so git installs can resolve it.

[travis-image]: https://img.shields.io/travis/openstax/pattern-library.svg
[travis-url]: https://travis-ci.org/openstax/pattern-library
[dependency-image]: https://img.shields.io/david/openstax/pattern-library.svg
[dependency-url]: https://david-dm.org/openstax/pattern-library
[dev-dependency-image]: https://img.shields.io/david/dev/openstax/pattern-library.svg
[dev-dependency-url]: https://david-dm.org/openstax/pattern-library#info=devDependencies
[coverage-image]: https://img.shields.io/codecov/c/github/openstax/pattern-library.svg
[coverage-url]: https://codecov.io/gh/openstax/pattern-library
