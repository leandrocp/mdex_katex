# Changelog

## [0.4.0](https://github.com/leandrocp/mdex_katex/compare/v0.3.0...v0.4.0) (2026-12-29)

### Breaking Changes

- Require Elixir 1.16
- mdex 0.16 needs a parser. To migrate, add `{:mdex_native, "~> 0.5"}` or `{:mdex_pure, "~> 0.1"}` to your deps.

### Features

- **Breaking:** Require Elixir 1.16 in [\#51](https://github.com/leandrocp/mdex_katex/pull/51)

### Other Changes

- Adopt GitHub Actions workflow dependency lockfile in [\#41](https://github.com/leandrocp/mdex_katex/pull/41)

## [0.3.0](https://github.com/leandrocp/mdex_katex/compare/v0.2.1...v0.3.0) (2026-10-01)

### Features

- **Breaking:** Emit plugin markup as MDEx.Raw nodes by @leandrocp in [#35](https://github.com/leandrocp/mdex_katex/pull/35)

## [0.2.1](https://github.com/leandrocp/mdex_katex/compare/v0.2.0...v0.2.1) (2026-03-30)


### Features

* add katex_options ([#18](https://github.com/leandrocp/mdex_katex/issues/18)) ([d5bb8d6](https://github.com/leandrocp/mdex_katex/commit/d5bb8d618bd19f9d0198ab06e3a75955a3e81383))

## 0.2.0 - 2026-03-10

### Added
- Render inline math (@nefty)

## 0.1.1 - 2026-01-09

### Changed
- Depend on MDEx >= 0.9.0

## 0.1.0 - 2025-11-17

Initial release.
