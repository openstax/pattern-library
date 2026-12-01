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

The npm package is published to GitHub Packages as `@openstax/pattern-library`. Add this to your
project's `.npmrc`, with a token that can read packages:

```
@openstax:registry=https://npm.pkg.github.com
```

Then `npm install @openstax/pattern-library` and import from
`@openstax/pattern-library/core/pattern-library/...`.

Installing straight from git (`openstax/pattern-library#<tag>`) still works.

## Releasing

1. Bump the version in both `package.json` and `pattern-library.gemspec`, and merge to `master`.
2. Create a GitHub Release from `master` whose tag is the version, with no `v` prefix (for example `1.6.0`).
3. Publishing the release runs `.github/workflows/publish.yml`, which checks that the tag, `package.json`
   and the gemspec agree, then publishes to GitHub Packages. A version with a `-` suffix
   (for example `1.7.0-pre.1`) is published with the `next` dist-tag. A version can only be published once.

[travis-image]: https://img.shields.io/travis/openstax/pattern-library.svg
[travis-url]: https://travis-ci.org/openstax/pattern-library
[dependency-image]: https://img.shields.io/david/openstax/pattern-library.svg
[dependency-url]: https://david-dm.org/openstax/pattern-library
[dev-dependency-image]: https://img.shields.io/david/dev/openstax/pattern-library.svg
[dev-dependency-url]: https://david-dm.org/openstax/pattern-library#info=devDependencies
[coverage-image]: https://img.shields.io/codecov/c/github/openstax/pattern-library.svg
[coverage-url]: https://codecov.io/gh/openstax/pattern-library
