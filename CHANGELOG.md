# Changelog
All notable changes to this project will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed
- ci: use the upgrade-status:analyze command name

## [3.1.6] - 2026-12-14
### Added
- feat: declare Drupal 12 compatibility in `core_version_requirement`
- build(deps): allow drupal/coder ^9
- test: add PHPUnit attributes, keeping the doc-comment annotations for Drupal 10

### Changed
- ci: run Upgrade Status on Drupal 11.3 to report Drupal 12 readiness
- docs(readme): update the supported Drupal versions
- ci: run Upgrade Status on Drupal 11.4
- docs(gitlab-ci): refresh outdated Drupal versions in comments
- ci(gitlab-ci): strip the PHPUnit attributes for phpstan on previous major
- ci: test Drupal 11.5 as a stable version
- build(docker): use Drupal 11.5 as default base image
- ci: run Upgrade Status on Drupal 11.5
- ci(gitlab): always run the next minor Drupal version
- docs(gitlab-ci): refresh outdated Drupal versions in comments

### Removed
- ci: remove PhpDeprecationDetector (phpdd) job, tool and docs

### Fixed
- fix(ci): use the PHPMD 3 `analyze` command
- fix(phpcs): remove the stray `>` after the exclude patterns
- test: compare the allowed HTML tags regardless of their order

## [3.1.5] - 2026-09-17
### Added
- build: add official support of drupal 11.4

### Fixed
- fix: add 'codesniffer' to cspell ignore wordlist

### Security
- chore(deps): update all javascript dependencies

## [3.1.4] - 2026-06-08
### Changed
- update CI and Dockerfile versions

### Security
- upgrade all javascript dependencies

### Added
- feat: add logo.png for project browser

## [3.1.3] - 2026-03-13
### Fixed
- fix invalid CKEditor plugin registration - Issue #3577482 by arturs.v, rhayun, teebo, riaan burger, wengerk, lisotton, thomas kaisuka: Advanced image plugin breaks CKEditor after Drupal core 11.3.4 update
- fix a null check for `viewElement` - Issue #3576084 by lazzyvn, nickolaj, wengerk: Cannot read properties of undefined (reading 'getChildren')

## [3.1.2] - 2026-01-26
### Added
- add official support of drupal 11.3
- add official support of drupal 10.6

## [3.1.1] - 2025-10-06
### Fixed
- fix Gitlab stylelint not working with custom .stylelintrc.json

## [3.1.0] - 2025-07-24
### Added
- add official support of drupal 10.5
- add official support of drupal 11.2

### Fixed
- fix Update to CK Editor 45 in Drupal 10.5 Causing Editor Ribbon to Disappear - #3530984

### Changed
- remove scanning CSS/JS with phpcs (deprecated and support will be removed in PHP_CodeSniffer 4.0)

### Removed
- remove legacy version annotation on docker-compose.yml
- drop coverage of Drupal 10.2.x
- drop coverage of Drupal 10.3.x
- drop coverage of Drupal 10.4.x
- drop coverage of Drupal 11.0.x
- drop coverage of Drupal 11.1.x

## [3.0.1] - 2025-04-23
### Added
- add official support of drupal 10.4
- add official support of drupal 11.1

### Changed
- pass all dataprovider phpunit to static methods
- update Docker MariaDB 10.3 -> 10.6

### Removed
- remove legacy version annotation on docker-compose.yml
- drop coverage of Drupal 10.0.x
- drop coverage of Drupal 10.1.x
- drop coverage of Drupal 10.2.x

### Fixed
- fix attributs removed when input field is cleared - #3512964

### Security
- upgrade javascript dependencies

## [3.0.0] - 2024-05-03
### Removed
- drop support of drupal 9.x
- drop support of CKEditor 4.x

### Added
- add official support of drupal 11

## [2.3.0] - 2024-04-08
### Fixed
- fix latests phpcs latests changes

### Added
- add coverage of Drupal 10.1.x
- add coverage of Drupal 10.2.x
- add Drupal GitlabCI
- add eslitrc.json from Drupal Core
- add styleintrc.json from Drupal core
- add cpsell project words for Gitlab-CI
- add phpstan.neon in order to ignore new static() errors

### Fixed
- fix missing force execution in in order to set attributes even when the Balloon form has still not been used - Issue #3337618 by mvogel

## [2.2.0] - 2023-10-17
### Added
- CKEditor 5: Allow disabling the Balloon - Issue #3337623 by mvogel, wengerk
- CKEditor 5: automatically apply configured default CSS class - Issue #3337618 by mvogel

### Fixed
- fix running tests on multiple Drupal (9 & 10) with CKEditor4to5UpgradeCompletenessTest

### Changed
- improve UI of the EAI Ballon form Panel

### Removed
- remove hard dependency on ckeditor4 - #3337628
- remove hard dependency on ckeditor5 - #3337628

## [2.1.0] - 2023-01-16
### Added
- add official support of drupal 10.0 (with CKEditor 4)
- add support for CKEditor 5 - Issue #3333406 by wengerk: CKEditor 5 compatibility
- upgrade path from CKEditor 4 to CKEditor 5
- add official support of drupal 9.5

### Removed
- drop support of drupal below 9.3.x
- drop support of drupal below 9.4.x

## [2.0.0] - 2022-10-21
### Changed
- move changelog format in order to use Keep a Changelog standard
- force functional tests to fail on risky (skipped) tests
- disable deprecation notice PHPUnit
- drop support of drupal 8.8 & 8.9

### Added
- add dependabot for Github Action dependency
- add upgrade-status check
- add coverage for Drupal 9.3, 9.4 & 9.5

### Removed
- remove satackey/action-docker-layer-caching on Github Actions
- remove trigger github actions on every pull-request, keep only push

### Fixed
- fixed docker test Javascript on CI
- fix issue #3257427: When adding an image with align filter selected it doesn't works properly

## [2.0.0-beta1] - 2020-07-03
### Fixed
- close #3045122 - fix Drupal-CI Composer failure since Drupal 8.7.x+ - Update of drupal/coder squizlabs/php_codesniffer"
- replace drupal_ti by wengerk/docker-drupal-for-contrib
- ensure compatibility with Drupal 8.8+
- ensure compatibility with Drupal 9

## [1.0.0-beta5] - 2018-11-29
### Fixed
- fix #2987982 - Classes not saving on captioned images
- fix #3010610 - Removes links on images

## [1.0.0-beta4] - 2018-02-21
### Fixed
- fix #2919949 - The originalUpcast trigger a false positif
- fix #2930454 - Doesn't work with imce image button
- fix #2943420 - A parsing error, in the code below, with title and id attributes, while editing content

## [0.0.1] - 2017-03-07
### Added
- First draft.

[Unreleased]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.6...HEAD
[3.1.6]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.5...3.1.6
[3.1.5]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.4...3.1.5
[3.1.4]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.3...3.1.4
[3.1.3]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.2...3.1.3
[3.1.2]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.1...3.1.2
[3.1.1]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.1.0...3.1.1
[3.1.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.0.1...3.1.0
[3.0.1]: https://github.com/antistatique/drupal-editor-advanced-image/compare/3.0.0...3.0.1
[3.0.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-2.3...3.0.0
[2.3.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-2.2...8.x-2.3
[2.2.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-2.1...8.x-2.2
[2.1.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-2.0...8.x-2.1
[2.0.0]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-2.0-beta1...8.x-2.0
[2.0.0-beta1]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-1.0-beta5...8.x-2.0-beta1
[1.0.0-beta5]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-1.0-beta4...8.x-1.0-beta5
[1.0.0-beta4]: https://github.com/antistatique/drupal-editor-advanced-image/compare/8.x-1.0-beta1...8.x-1.0-beta4
[0.0.1]: https://github.com/antistatique/drupal-editor-advanced-image/releases/tag/8.x-1.0-beta1
