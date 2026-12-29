# Contributing to oxiguitar-audio-cpal

Thank you for helping. Pull requests are welcome from anyone; the maintainer,
Mateus Rocha de Paula ([@mateusrdp](https://github.com/mateusrdp)), reviews them.
This repository is part of OxiGuitar and follows
[its contributing guide](https://github.com/mateusrdp/oxiguitar/blob/develop/CONTRIBUTING.md)
(code standards, file headers, test files, design principles). What follows
is the part every pull request meets first.

## Branches and pull requests

- `develop` is where work lands. Branch from it and open your pull request
  against it.
- `main` holds released work. Only the maintainer merges into it and tags
  releases.
- Feature branches are squash-merged into `develop`; `develop` is merged
  into `main` with a merge commit.
- CI must be green. The `ci-success` check sums up every other job.
- CI tests pull requests on Linux, and doesn't test changes to documents.
  Windows and macOS are tested before each release, or when the maintainer
  asks for them ([what CI tests, and when](https://github.com/mateusrdp/oxiguitar-packages/blob/main/docs/manual/src/how-it-works.md#what-ci-tests-and-when)).

## Releases and SDK bumps

This repository is released with the Release button of
[oxiguitar-packages](https://github.com/mateusrdp/oxiguitar-packages); the
`v*` tag it pushes is the release (there is no Release workflow, no GitHub
Release page and nothing on crates.io). Four plugins depend on that tag, so:

- A change to `oxiguitar-plugin`'s tag here always comes first: merge it,
  release, and only then move the four plugins to the new tag in one pull
  request each (SDK tag and this tag together, `Cargo.lock` refreshed with
  `cargo update -p oxiguitar-audio-cpal -p cpal`).
- A change of the cpal version here goes the same way: the plugins use
  exactly this one.
- What a plugin's repository must do to depend on this one is on the manual's
  [How to use it](https://mateusrdp.github.io/oxiguitar-audio-cpal/use-cases.html)
  page. Keep it true when the dependencies change.

## Tests for every feature

Every feature has tests, and a row on the manual's Features page (`docs/manual/src/features.md`) naming them. A pull request that adds or changes a feature, or a plugin, adds or updates both. Before opening it, run `python3 scripts/test-all.py`: everything must pass. CI checks the Features page on every system it tests; the full run, against the newest OxiGuitar release, is yours.

You keep the copyright on what you contribute.
