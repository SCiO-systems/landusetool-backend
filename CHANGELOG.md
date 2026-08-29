# Changelog

All notable changes to this component are documented in this file, based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).

> **Note on dates/versions:** This component repository only has a `v1.1` git tag, and it currently points at a much later commit (2026-08-26) than the historical `v1.1` release date (9 May 2022) recorded in the umbrella repo's release table. There is no `v1.0` tag here at all. The version boundaries below were reconstructed by matching each commit's date against the umbrella repo's release dates (28 March 2022 for v1.0, 9 May 2022 for v1.1), not from the git tag itself — a maintainer may want to fix the `v1.1` tag placement. See the pull request for a list of commits whose purpose was unclear and were left out of this file.

## [Unreleased]

### Changed
- Added a `LICENSE` file and updated the `README`.

## [1.1] - 2022-05-09

### Added
- Added evaluations for SLM (Sustainable Land Management) proposals.

### Changed
- Updated the indicators seed data used to populate the database.

## [1.0] - 2022-03-28

### Added
- Initial project setup: user accounts with avatars, and a GitHub Actions CI pipeline.
- Users can be invited to a project, with duplicate invites prevented and a list of pending invites available.
- Country-level "LDN target" data can be listed, with failed lookups (404) skipped instead of cached.
- Projects can be created, updated, and assigned an acronym (length-limited) and country ISO code.
- Projects support scenarios and a land-use transition matrix.
- WoCAT technologies can be fetched and are returned per project, including a single-technology endpoint.
- Projects can store extra fields, a polygon boundary, and land-use classes with details.
- All of a project's scenarios can be deleted via a dedicated endpoint.
- Uploaded files are validated to ensure they have a proper file extension.
- Projects can have a custom land degradation map attached.
- Full project publishing workflow: publish, update step, finalise, and delete a project (along with its dependent files and users).
- Region-of-interest (ROI) hectare calculations, including support for custom ROI files and automatic land-cover extraction.
- Focus-area API: create focus areas, upload and delete their files, and record evaluations.
- Project data preprocessing runs as a scheduled background job (via Redis-backed queues), with Docker-based deployment support and AWS token generation for file access.
- A project's land use map, status ("draft" by default), user role, and avatar/identity-provider info are returned by the API.
- Request logging (including query string parameters) and a debug bar for local development.
- HTTPS is enforced outside local environments.

### Changed
- Upgraded the Laravel framework from 8.73.2 to 8.75.0.
- Renamed the "LDN targets" concept to "country level links" for clarity.
- Adjusted user permission checks and the fields accepted when creating/updating a project.
- Land-use class data and project polygons are now properly JSON-decoded, including when a polygon has been overridden.
- File upload validation and the way uploaded files are matched to the correct extension were tightened up.
- User search was made case-sensitive again after being unintentionally changed.

### Fixed
- Fixed several endpoints that referenced the wrong controller or had broken imports.
- Fixed a bug that could cause file uploads or AWS token generation to fail.
- Fixed duplicate outgoing requests and an issue where a project's files could not be found correctly.
- Fixed an issue where a user's avatar URL could be returned empty.
- Fixed several typos in API responses and in the hectare-calculation logic.

### Removed
- Removed the freeform "polygon" field type in favor of the structured project boundary field.
- Removed duplicate file extensions that could appear at the end of a hashed filename.
