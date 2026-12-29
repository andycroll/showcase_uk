# Change Log
All notable changes to this project will be documented in this file.
This project adheres to [Semantic Versioning](http://semver.org/).

## [1.1.1] - 2026-12-29

### Added
- Ruby 4.1 in the CI test matrix. No code changes.

## [1.1.0] - 2026-11-03

### Changed
- Uses cinebase 5.9: performances take the raw `title:`, so audience labels become variants, and series prefixes such as `Met Opera:` become the performance's `event`.

### Fixed
- A film club credit after a dash, such as `Black Christmas- Leicester Film Club`, is removed.

## [1.0.0] - 2026-10-31

### Added
- `ShowcaseUk::Cinema.all` and `ShowcaseUk::Cinema.new(id)` for Showcase's open UK cinemas, read from the theatre list in the showcasecinemas.co.uk daily build, with addresses, postcodes and `latitude`/`longitude`.
- `ShowcaseUk::Performance.at(id, from:, to:)`, from one schedule request for the whole range plus one request per 50 films, with booking links, variants, languages, festivals and film years from titles.
- Showcase's own variants: `xplus`, `4k`, `hfr`, `infinity_vision`, `directors_hall`, and `arts` for event cinema.
- Built on `cinebase/boxoffice`, the client for Webedia "Movies Pro" websites that Everyman shares.
- Hand-written fixtures, a live shape test that checks real responses without storing them, and GitHub Actions CI and release workflows.
