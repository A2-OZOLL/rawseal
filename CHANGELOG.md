# Changelog

## 0.1.1 (2026-12-15)

Documentation release. Apart from one help text, the code is unchanged from 0.1.0.

- The README opens with what `rawseal` is for and what `rawseal verify` prints when a sealed file was changed.
- `tail --limit` is documented as reading from the start of the store, in the README and in `rawseal tail --help` (thanks to @dhruvmankame).
- README links are absolute, so they work on PyPI, and the package metadata now lists the repository, issues and changelog.
- The README has new Related tools and Contributing sections.

## 0.1.0 (2026-12-07)

- Added a single-host JSON Lines writer with durable sequence allocation, flush tracking, and restart recovery.
- Added verified Zstandard sealing and hash-chained daily manifests with coverage checks.
- Added ordered replay and live tailing, a command-line interface, and an offline synthetic demo.
