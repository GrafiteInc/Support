# Change Log - Grafite Support
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).
----

## [v1.10.1] - 2026-12-23

### Fix
- require patched pint and phpunit releases

## [v1.10.0] - 2026-11-03

### Feat(views)
- add dark mode and standalone docs/up pages

### Feature
- stringy got language skills

## [v1.9.0] - 2026-04-07

### Feature
- stringy enhancements

### Chore
- update readme

## [v1.8.0] - 2026-02-23

### Added
- New `HasLocking` trait for model locking functionality
- `ModelLockedException` for handling locked model errors
- Lock timeout based on 15-minute inactivity (no updates to `updated_at`)
- Session-based locking to prevent same user on different machines from bypassing locks

## [v1.7.1] - 2025-10-01

### Feature
- all new app version tracker

### Refactor
- overhaul of the default error page

## [v1.7.0] - 2025-05-05

### Added
- New error page handler for CloudFlare

## [v1.6.1] - 2024-10-07

### Fixed
- Small issue with file naming

## [v1.6.0] - 2024-10-07

### Added
- App versions from changelog
- Changelog parsing in docs
- New link to docs

## [v1.5.0] - 2024-07-08

### Added
- MermaidJS support for docs component

## [v1.4.2] - 2024-06-03

### Changed
- Tighter controls on keyword destinction

## [v1.4.1] - 2024-04-24

### Fixed
- Minor UI fix

## [v1.4.0] - 2024-03-13

### Added
- Docs endpoint

## [v1.3.0] - 2024-03-12

### Added
- Support for Laravel 11

## [v1.2.4] - 2024-03-06

### Added
- Collect macros

### Fixed
- Issue with URL matching

## [v1.2.3] - 2024-01-15

### Fixed
- Minor issue with cloudflare config

## [v1.2.2] - 2024-01-15

### Fixed
- Issue with cloudflare

## [v1.2.1] - 2024-01-15

### Fixed
- Issue with cloudflare

## [v1.2.0] - 2023-12-13

### Added
- Command for purging cache on cloudflare

## [v1.1.1] - 2023-09-12

### Fixed
- Issue with features

## [v1.1.0] - 2023-09-12

### Added
- More common components from apps

## [v1.0.1] - 2023-09-11

### Changed
- Code styling

## [v1.0.0] - 2023-06-09

### Changed
- Initial release
