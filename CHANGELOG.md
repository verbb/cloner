# Changelog

## 3.1.1 - 2026-12-28

### Changed
- Updated the frontend build toolchain to Vite 8.4.6.

## 3.1.0 - 2026-11-29

### Added
- Added cloning for fields ([#7](https://github.com/verbb/cloner/issues/7)).
- Added cloning for Events event types, Wishlist list types and Gift Voucher voucher types ([#8](https://github.com/verbb/cloner/issues/8)).

## 3.0.6 - 2026-10-22

### Changed
- Updated the frontend build toolchain to Vite 8.3.4.

## 3.0.5 - 2026-10-07

### Fixed
- Fixed Craft database updates failing when Cloner is loaded.

## 3.0.4 - 2026-10-02

### Changed
- Updated the required version of `verbb/base` to 3.0.19.

### Fixed
- Fixed a high-severity missing authorization vulnerability.
- Fixed a moderate-severity CSRF vulnerability.
- Fixed clones dropping Craft 5 settings, field layout card and thumbnail configuration, environment-aware site values, and raw filesystem references.
- Fixed volume clones using overlapping filesystem paths.
- Fixed image transforms failing to clone.
- Fixed the clone button not appearing for global sets.
- Fixed clone controls appearing when administrative changes are disabled.
- Fixed invalid clone sources and permission-copy failures producing incomplete clones or server errors.

## 3.0.3 - 2026-09-14

### Changed
- Updated documentation for clearer, more consistent guidance.

## 3.0.2 - 2025-07-19

### Changed
- Merge changes from Cloner 2.0.5.

## 3.0.1 - 2024-09-07

### Fixed
- Fix Entry Type cloning, and support ajax-based, filterable admin tables.

## 3.0.0 - 2024-05-11

### Changed
- Now requires PHP `8.2.0+`.
- Now requires Craft `5.0.0+`.

## 2.0.5 - 2025-07-18

### Changed
- Update English translations.

## 2.0.4 - 2023-09-19

### Changed
- New plugin icon.

## 2.0.3 - 2022-10-09

### Fixed
- Fix an error when cloning sites.

## 2.0.2 - 2022-10-08

### Fixed
- Fix being unable to clone sites.
- Fix an error when cloning Filesystems.
- Fix an error when cloning.

## 2.0.1 - 2022-09-08

### Added
- Add missing English translations.

### Changed
- Replace deprecated `Craft.postActionRequest()` for JS.

### Fixed
- Fix a type error when cloning objects.

## 2.0.0 - 2022-07-10

### Changed
- Now requires PHP `8.0.2+`.
- Now requires Craft `4.0.0+`.

## 1.2.2 - 2020-11-19

### Fixed
- Fix not cloning UI elements for all element types.

## 1.2.1 - 2020-09-29

### Fixed
- Fix error when cloning an entry type.

## 1.2.0 - 2020-09-03

### Changed
- Now requires Craft 3.5+.

### Fixed
- Fix error when cloning an entry type in Craft 3.5+.

## 1.1.2 - 2020-04-16

### Fixed
- Fix logging error `Call to undefined method setFileLogging()`.

## 1.1.1 - 2020-04-15

### Changed
- File logging now checks if the overall Craft app uses file logging.
- Log files now only include `GET` and `POST` additional variables.

## 1.1.0 - 2020-01-29

### Added
- Craft 3.4 compatibility.

## 1.0.4 - 2019-11-27

### Added
- Add site cloning support.

## 1.0.3 - 2019-05-18

### Fixed
- Fix error when special characters are in the name for cloned items.

## 1.0.2 - 2019-03-13

### Fixed
- Fix cloner button not entry types screen when only one entry type exists.

## 1.0.1 - 2018-11-28

### Fixed
- Fixed an issue where registering plugin resources caused other plugins to fail catastrophically.

## 1.0.0 - 2018-11-19

- Initial release.
