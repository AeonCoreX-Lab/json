# json

Path access, deep merge, RFC 7396 merge-patch, and query helpers for JSON
in [XPhage](https://github.com/xphage-lang/XPhage) — an official
**AeonCoreX-Lab** package.

```xphage
~link "json"

pulse main() {
    atom doc = jsonext_parse_or(
        "{\"user\":{\"name\":\"Ada\",\"roles\":[\"admin\",\"dev\"]}}",
        json_object_empty())
    atom name = jsonext_get_path_str_or(doc, "user.name", "unknown")
    beam f"name: {name}"
}
```

## Why this package exists (and the naming)

XPhage's standard library already ships a complete JSON module, reached
with the same `~link "json"`: the `Json` type, `json_parse`,
`json_stringify`, `json_stringify_pretty`, constructors, accessors, and
`json_equal`. This package does **not** reimplement any of that. It
extends the stdlib type with the operations programs reach for next —
paths, merge/patch, recursive search, flattening, and text-level
conveniences.

Because one `~link "json"` brings in both layers, the prefixes keep them
apart and collision-free:

| Prefix | Layer | Examples |
|---|---|---|
| `json_` | XPhage standard library | `json_parse`, `json_stringify`, `json_get` |
| `jsonext_` | this package | `jsonext_get_path`, `jsonext_merge` |
| `jsonextx_` | this package, private helpers | — |

A call site always shows which layer it is using.

## Install

In an XPhage project managed by [XPM](https://github.com/xphage-lang/XPM):

```sh
xpm add json
```

then `~link "json"` in your source and `xpm run`. Requires XPhage
≥ 0.1.0. There are no dependencies beyond the standard library.

## What you get

**Paths** — one grammar for reading and writing nested values:

```xphage
jsonext_get_path(doc, "addr.city")        // Option<Json>
jsonext_get_path(doc, "tags[0]")          // bracket index
jsonext_get_path(doc, "[\"a.b\"].c")      // quoted key containing a dot
jsonext_get_path_str_or(doc, "addr.city", "unknown")
jsonext_get_path_int_or(doc, "server.port", 8080)
jsonext_set_path(doc, "server.tls.enabled", json_bool(true))  // pure; creates containers
jsonext_remove_path(doc, "tags.0")        // pure; shifts the array
```

**Merge and patch**:

```xphage
jsonext_merge(defaults, user)        // deep merge; b wins, arrays replace
jsonext_merge_shallow(a, b)          // top level only
jsonext_merge_patch(target, patch)   // RFC 7396: null in patch deletes
jsonext_diff_keys(a, b)              // sorted top-level keys that differ
```

**Query**:

```xphage
jsonext_find_key(doc, "zip")   // first value under that key, anywhere
jsonext_flatten(nested)        // Option<Vec<Json>>, leaves in order
jsonext_depth(doc)             // scalars 0, empty container 1, ...
jsonext_count_nodes(doc)
jsonext_values(doc)            // children, deterministic order
jsonext_keys(doc)              // sorted keys (empty Vec for non-objects)
jsonext_is_empty(v)            // null / "" / [] / {}
jsonext_to_int(v)              // Some only for integral numbers in int range
```

**Text conveniences**:

```xphage
jsonext_is_valid(text)
jsonext_parse_error(text)      // Option<str>: "byte <n>: <message>"
jsonext_parse_or(text, fallback)
jsonext_compact(text)          // parse + compact re-emit, sorted keys
jsonext_pretty_text(text)
jsonext_equal_text(a, b)       // deep equality ignoring key order/space
jsonext_stringify_pretty_indent(v, 4)
```

Full signatures and semantics: [docs/api.md](docs/api.md). A guided
tour: [docs/getting-started.md](docs/getting-started.md).

## Semantics

- **Pure / value semantics.** Inputs are never modified; set, remove,
  and merge return new values.
- **Failure is `Option`/`Result`**, never a panic and never a silent
  default. The only defaulting pulses are the explicit `_or` forms.
- **Stdlib rules apply** to the underlying value: object keys sort on
  output, duplicate parsed keys are last-wins, numbers are floats with
  the stdlib's formatting (integers in `int` range round-trip exactly;
  other numbers render with 6 significant digits).
- **No closures** are used or needed; recursion walks the tree.

## Modular architecture

This package is also a worked example of XPhage's modular architecture.
The library is logic layer only — `.xh` modules with no entry point, no
I/O, and no globals:

```
src/
  merge.xh   deep/shallow merge, merge-patch, key diff
  path.xh    path get/set/remove + typed getters
  query.xh   find / flatten / depth / count / conversion
  lib.xh     package entry ([lib] in xpm.toml): text conveniences,
             pretty printing, and the package documentation
```

XPM merges a package's `src/*.xh` in sorted order with the `[lib]` entry
last, so each module may use the ones before it (`lib.xh` builds on all
three). Consumers just write `~link "json"`; XPM passes the files to the
compiler for them.

The examples show the two ways a *consumer* can be structured:

- [`examples/basic.xp`](examples/basic.xp) — the beginner on-ramp: one
  `.xp` file with everything in one place. In a real project this is
  `src/main.xp`.
- [`examples/split/`](examples/split/) — the split form as a project
  grows: [`logic.xh`](examples/split/logic.xh) holds the application's
  JSON rules as pure pulses (testable, reusable), and
  [`main.xp0`](examples/split/main.xp0) is the execution layer — entry
  point and output only. There is no `.xui` UI layer in this example;
  Fusion UI is on the XPhage roadmap and will fill that seat.

Same library, same pulses either way — the layers are about where
*your* code lives, not about different APIs.

## Honest limits

- Paths are a small, predictable grammar, not JSONPath: no wildcards,
  filters, or recursive descent. Keys containing `.` or `[` need the
  quoted-bracket form (`["a.b"]`).
- Number precision/formatting is the stdlib's (see above); this package
  adds no arbitrary-precision numbers.
- Whole documents only — no streaming or incremental parsing.
- `jsonext_diff_keys` is a top-level key diff, not a general structural
  diff.

## Tests

Value-checked suite (68 checks) plus both examples:

```sh
bash tests/run_tests.sh              # transpiler backend
BACKEND=xil bash tests/run_tests.sh
BACKEND=llvm bash tests/run_tests.sh # needs an LLVM-enabled compiler
```

The script discovers the compiler via `$XPHAGE`, `$XPHAGE_HOME`, or
`PATH`, and compiles in XPM's merge order (stdlib modules, then this
package's `src/*.xh` with `lib.xh` last, then the entry point) — exactly
what a consumer build through XPM compiles. All three backends pass.
CI runs the same script on Linux x86_64/ARM64 and macOS arm64 with the
latest official XPhage release.

## Versioning and releases

This package versions independently of other AeonCoreX-Lab packages.
See [CHANGELOG.md](CHANGELOG.md) and [RELEASING.md](RELEASING.md).

## License

AGPL-3.0 — see [LICENSE](LICENSE).

Version 0.1.1 adds `jsonext_get_path_float_or` (see `docs/`), requires XPhage 0.1.1, is signed on Spore (Ed25519), and its CI uses the official `xphage-lang/setup-xphage@v1` action.
