# Changelog

All notable changes to this integration are documented here. The format follows
[Keep a Changelog](https://keepachangelog.com/en/1.1.0/) and the project uses
[semantic versioning](https://semver.org/), bumped by the Release workflow.

Describe each change under `## [Unreleased]` as you make it. The Release workflow
moves that section under the version it ships, and the section becomes the notes of
the version's GitHub Release.

## [Unreleased]

## [1.0.7] - 2026-12-27

### Fixed

- Memory growth: the date formatters are now reused instead of being created again for every date, which could fill the memory of the container over time.

## [1.0.6] - 2026-12-22

- Maintenance release, no functional change.

## [1.0.5] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.4] - 2026-11-16

- Update `@gladysassistant/integration-sdk` to 0.16.1 (security update).

## [1.0.3] - 2026-11-16

- Maintenance release, no functional change.

## [1.0.2] - 2026-11-02

### Added

- Shop hours widget: new setting "Next days shown" (0 to 6). A shop in detail also
  shows the hours of the following days, public holidays marked; 6 shows the whole
  week.

## [1.0.1] - 2026-10-30

### Added

- The OpenStreetMap lookups go through overpass.ch only, with your own free key
  (new "overpass.ch key" setting: the key alone or its whole URL). No key: nothing
  is looked up, the shops and **Test the configuration** say so.
- Opening hours of several shops in the OpenStreetMap syntax, with French public
  holidays: one device per shop (open, minutes until it opens or closes).
- Opening hours found automatically: a shop written with no hours (`Name`, or
  `Name = auto: words`) takes the hours of the nearest matching shop on
  OpenStreetMap, around the Gladys houses (new "Search radius" setting, location
  access of the houses). Looked up once a day, kept in `/data/hours.json`.
- Shops around the houses in the Discovery tab: the 3 nearest shops of each kind
  checked (supermarkets, bakeries, pharmacies, post offices, recycling centres…) that
  publish their hours on OpenStreetMap, listed per Gladys house with their distance.
  A shop created from there works like a typed one, its hours kept up to date. New
  settings: the houses to search around, the kinds of shops to offer. **Test the
  configuration** looks again and says what the Discovery tab offers, or why nothing.
- Scene triggers: a shop opens soon, a shop closes soon (filter: the shop).
- Scene action: is a shop open.
- Dashboard widget: shop hours (all shops, or one in detail).
- Configuration-screen action: test the configuration.
- English, French, German and Spanish for every text and the documentation.
- CI (Prettier, ESLint, tests on Node 22 and 24, store checks, Docker build),
  multi-arch image build, Release and GitHub releases workflows, Dependabot.
- `SECURITY.md` and `CLAUDE.md`.

[Unreleased]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.7...HEAD
[1.0.7]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.6...v1.0.7
[1.0.6]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.5...v1.0.6
[1.0.5]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.4...v1.0.5
[1.0.4]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.3...v1.0.4
[1.0.3]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.2...v1.0.3
[1.0.2]: https://github.com/prohand/gladys-horaires-commerces/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/prohand/gladys-horaires-commerces/releases/tag/v1.0.1
