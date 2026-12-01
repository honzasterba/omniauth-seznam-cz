# Changelog
All notable changes to this project will be documented in this file.

## 2.0.1 - 2026-12-01

### Fixed
- `info.email` is the verified `email` from Seznam.cz. Seznam.cz can send an empty `username` and `domain`, which made the email `@`. Without a verified email it falls back to `username@domain`, and it is `nil` when both are missing.

### Changed
- The specs stub `callback_url`, which omniauth-oauth2 1.9 and later call from `authorize_params`.

## 2.0.0 - 2026-09-28

### Changed
- Require oauth2 `~> 2.0` and omniauth-oauth2 `~> 1.8`.
- Upgrade rubocop to 1.x and fix the offenses that it reports.

### Fixed
- The user info request uses `snaky: false`, so `raw_info` keeps the original keys from Seznam.cz, such as `contact-phone` and `avatar-url`.

## 1.1.0 - 2024-02-17

### Changed
- Allow any oauth2 version below 2 (was `~> 1.1`).
- Allow any omniauth-oauth2 version below 2 (was `~> 1.7.1`).
- Remove the version limits from the development dependencies.

## 1.0.0 - 2022-01-12

### Added
- copied from https://github.com/zquestz/omniauth-google-oauth2

### Deprecated
- Nothing.

### Removed
- Nothing.

### Fixed
- Nothing.
