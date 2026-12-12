# Changelog

All notable changes to json are documented here.

Format follows [Keep a Changelog](https://keepachangelog.com/en/1.1.0/);
versioning follows [Semantic Versioning](https://semver.org/) — see
[RELEASING.md](RELEASING.md) for how a release is cut. This package
versions independently of every other AeonCoreX-Lab package.

**How this file is used:** entries go under `[Unreleased]` *as the work
happens* — in the same commit or PR as the change. When
`scripts/cut-release.sh` runs at release time, it moves
`[Unreleased]`'s content under the new version heading automatically
and generates the GitHub release body from it. An empty `[Unreleased]`
at release time fails the release preflight, so keep it current.

## [Unreleased]

## [0.1.1] - 2026-12-12

### Added

- New helpers in 0.1.1: `jsonext_get_path_float_or` and companions (see API docs),
  verified with the current XPhage 0.1.1 compiler.
- CI and release workflows now use the official
  `xphage-lang/setup-xphage@v1` GitHub Action.
- This release is published to Spore with an Ed25519 signature
  (signed publish); consumers verify it before download.


## [0.1.0] - 2026-12-11

The first release of `json`, an official AeonCoreX-Lab
package for the [XPhage](https://github.com/xphage-lang/XPhage)
programming language. XPhage's standard library already ships
a complete JSON module (`Json`, `json_parse`,
`json_stringify`); this package extends that type with the
operations programs reach for next. Every pulse added here
uses the `jsonext_` prefix so it can never collide with the
stdlib `json_` surface that the same `~link "json"` brings in.

### Added

- Path access: `jsonext_get_path` / `jsonext_set_path` / `jsonext_remove_path` with dotted, numeric, bracket-index, and quoted-bracket segments (`addr.city`, `tags[0]`, `["a.b"].c`), plus typed getters with and without fallbacks. Updates are pure and create missing intermediate containers.
- Deep merge (`jsonext_merge`), shallow merge, RFC 7396 merge-patch (`jsonext_merge_patch`, null deletes), and top-level `jsonext_diff_keys`.
- Query helpers: recursive `jsonext_find_key`, deep `jsonext_flatten`, `jsonext_depth`, `jsonext_count_nodes`, `jsonext_values`, `jsonext_keys`, `jsonext_is_empty`, and integral `jsonext_to_int`.
- Text conveniences: `jsonext_is_valid`, `jsonext_parse_error`, `jsonext_parse_or`, `jsonext_compact`, `jsonext_pretty_text`, `jsonext_equal_text`, and `jsonext_stringify_pretty_indent` for a chosen indent width.
- Modular logic-layer layout (`src/merge.xh`, `src/path.xh`, `src/query.xh`, `src/lib.xh`), a beginner single-file example (`examples/basic.xp`), and a split logic/execution example (`examples/split/logic.xh` + `main.xp0`).
- Value-checked test suite (68 checks) verified on the transpiler, XIL, and LLVM backends; CI on Linux x86_64/ARM64 and macOS arm64 with the latest official XPhage release.

### Known gaps

- Paths are a small grammar, not JSONPath: no wildcards, filters, or recursive descent; keys containing `.` or `[` need the quoted-bracket form.
- Number formatting and precision are the stdlib's (floats, 6-significant-digit rendering); object key order is sorted on output, as in the stdlib.
- No streaming or incremental parsing; whole documents only.
