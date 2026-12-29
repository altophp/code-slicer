# Changelog

## [0.8.0] - 2026-12-29

### Added

- Select whole lines by the first literal match in a `CodeSlice`.
  `fromLine()` and `throughLine()` include the matching line.
  `afterLine()` and `beforeLine()` exclude it.
- A missing marker raises `SourceTextNotFound`. Empty or multiline markers
  raise `InvalidArgumentException`.

### Changed

- Remove the PHP upper bound in Composer. The minimum remains PHP 8.4.

## [0.7.0] - 2026-09-20

- Extract immutable source-code slices by line, text, or language structure.
- Preserve exact source content, byte ranges, and original line numbers.
- Support structural selectors for PHP, JavaScript, TypeScript, CSS, and Twig.

[0.8.0]: https://github.com/altophp/code-slicer/compare/v0.7.0...v0.8.0
[0.7.0]: https://github.com/altophp/code-slicer/releases/tag/v0.7.0
