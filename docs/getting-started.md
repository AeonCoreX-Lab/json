# Getting Started with json

`json` extends the XPhage standard library's JSON module. One
`~link "json"` brings in both layers: stdlib pulses (`json_parse`,
`json_stringify`, the `Json` type) and this package's pulses
(`jsonext_*`). The prefixes never collide, and a call site always shows
which layer it uses.

## Install

```sh
xpm add json
```

Requires XPhage ≥ 0.1.0. No dependencies beyond the standard library.

## Parse and read with paths

```xphage
~link "json"

pulse main() {
    atom text = "{\"server\":{\"host\":\"localhost\",\"port\":8080},\"tags\":[\"a\",\"b\"]}"
    atom doc = jsonext_parse_or(text, json_object_empty())

    atom host = jsonext_get_path_str_or(doc, "server.host", "127.0.0.1")
    atom port = jsonext_get_path_int_or(doc, "server.port", 80)
    atom first_tag = jsonext_get_path_str_or(doc, "tags.0", "none")
    beam f"{host}:{port} tag={first_tag}"
}
```

Path segments are dotted names, numeric segments or `[n]` for arrays,
and `["quoted key"]` for keys containing dots or brackets. A path that
does not resolve — missing key, out-of-range index, scalar in the way,
malformed path — is `Option.None` from `jsonext_get_path`, or the
fallback from the `_or` forms. Nothing panics.

When bad input should be an error you handle, use the stdlib parser
directly and probe the `Result`:

```xphage
atom r = json_parse(text)
probe r {
    diverge Result.Ok(doc) -> { beam json_stringify(doc) }
    diverge Result.Err(e) -> { beam f"bad JSON at byte {e.position}: {e.message}" }
}
```

`jsonext_parse_error(text)` gives the same information as one string,
and `jsonext_is_valid(text)` as a bool.

## Update without mutating

`jsonext_set_path` and `jsonext_remove_path` return new values; the
original is untouched. Missing intermediate containers are created —
an object, or an array when the next segment is an index:

```xphage
atom updated = jsonext_set_path(doc, "server.tls.enabled", json_bool(true))
probe updated {
    diverge Option.Some(next) -> { beam json_stringify_pretty(next) }
    diverge Option.None -> { beam "update rejected" }
}
// `doc` still has no "tls" key.
```

Setting an array index equal to the length appends; skipping past the
end, or writing through a scalar, is `None`.

## Layer configuration with merge

```xphage
atom defaults = jsonext_parse_or("{\"ui\":{\"theme\":\"light\",\"page_size\":20}}", json_object_empty())
atom user = jsonext_parse_or("{\"ui\":{\"theme\":\"dark\"}}", json_object_empty())
atom settings = jsonext_merge(defaults, user)
// theme = "dark" (user wins), page_size = 20 (default kept)
```

`jsonext_merge` recurses into objects present on both sides; arrays and
scalars from the right replace wholesale. When a patch needs to
*delete* keys, use RFC 7396 merge-patch, where `null` means delete:

```xphage
atom patch = jsonext_parse_or("{\"ui\":{\"page_size\":null}}", json_object_empty())
atom patched = jsonext_merge_patch(settings, patch)
```

## Search and inspect

```xphage
atom zip = jsonext_find_key(doc, "zip")     // first "zip" anywhere
atom flat = jsonext_flatten(nested_array)   // Option<Vec<Json>>
atom depth = jsonext_depth(doc)
atom keys = jsonext_keys(doc)               // sorted
```

## Text in, text out

```xphage
atom compact = jsonext_compact("{ \"b\" : 2, \"a\" : 1 }")  // Some("{\"a\":1,\"b\":2}")
atom same = jsonext_equal_text("{\"a\":1}", "{ \"a\" : 1 }") // true
atom pretty = jsonext_stringify_pretty_indent(doc, 4)
```

## Structuring your program

Start with one `.xp` file (see `examples/basic.xp` in the repository).
As the program grows, split it: pure rules in `.xh` logic modules, the
entry point in a `.xp0` execution layer (see `examples/split/`). The
library itself is built the same way — `src/merge.xh`, `src/path.xh`,
`src/query.xh`, `src/lib.xh` — and the API is identical either way.

## Next

- [API Reference](api.md) — every pulse, with exact semantics.
- The stdlib `json` module documentation for `Json`, parsing, and
  number/string rules this package inherits.
