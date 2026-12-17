# Changelog

## 0.2.1 (2026-12-17)

- `verify --expect-low-volume YYYY-MM-DD` (repeatable, used with `--min-volume-ratio`) marks a day known to be quiet, such as a holiday or a short trading session. That day is not compared, and it is left out of other days' baselines, which reach further back for ordinary days. `verify_volume()` takes the same list as `expected_low_days`. Suggested by a reader of the launch article.
- A second `RawWriter` on the same raw directory is now refused even when it uses a different state directory. Before, only the state directory was locked, so two writers could share one raw directory and the second could cut the first writer's open part files and reuse its sequence numbers. The raw directory now has its own lock file, `.writer.lock`.
- `seal_pending` now redoes a sealed hour whose `.jsonl.zst` is damaged when the closed `.jsonl` copy is still there and matches the content hash in `seal.json`. Before, it reported the two files as different and kept both, so the hour never got a good sealed copy.
- `verify --min-volume-ratio`: baseline days on which a stream had 0 lines are left out of its median, so a run of empty days no longer turns the check off for that stream. A baseline manifest that cannot be read is now reported instead of being skipped quietly. A stream with no earlier lines is not compared, as before, and this is now documented.
- `verify --min-volume-ratio` reads each baseline manifest once per run instead of once per checked day; checking 1,000 days drops from seconds to well under a second. `verify_volume()` takes optional `days` and `cache` arguments for the same speed-up.

## 0.2.0 (2026-12-16)

- `rawseal verify --min-volume-ratio R [--baseline-days N]` reports a day as incomplete when a stream has fewer than `R` times its median line count over the previous `N` manifest days (default 7). This catches a day with no sequence gaps that is still much thinner than usual. Off by default; also available as `verify_volume()`. Suggested by a reader of the launch article.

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
