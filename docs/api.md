# json — API Reference

All pulses in this package use the `jsonext_` prefix and operate on the
standard library's `Json` type (brought in by the same `~link "json"`).
Stdlib pulses (`json_parse`, `json_stringify`, `json_get`, …) are
documented with the standard library and are not repeated here.
`jsonextx_*` names are private helpers.

Shared semantics: inputs are never modified; failure is
`Option`/`Result`, never a panic or silent default (the `_or` forms are
the explicit exception); object keys are sorted on output; numbers are
floats with the stdlib's formatting rules.

## Paths (`src/path.xh`)

Path grammar (a small subset, not JSONPath):

```
path    := ""                       (the root value itself)
         | segment (("." name) | bracket)*
segment := name | bracket
name    := one or more bytes other than '.' and '['
bracket := "[" digits "]"           (array index, >= 0)
         | "[\"" ... "\"]"          (object key; \" and \\ escapes)
```

Examples: `addr.city`, `tags.0`, `tags[0]`, `a["b.c"]`, `[0].name`. A
bare numeric name indexes an array and also matches an object key
`"0"` — the container decides. Keys containing `.` or `[` need the
quoted-bracket form.

### `jsonext_get_path(v: ref Json, path: str) -> Option<Json>`

The value at `path`; the empty path is the root. `None` for a malformed
path, missing key, out-of-range index, bracket index on an object, or a
scalar blocking the path.

### `jsonext_has_path(v: ref Json, path: str) -> bool`

True when the path resolves (a stored `null` counts as present).

### Typed getters

```xphage
jsonext_get_path_str(v, path)   -> Option<str>
jsonext_get_path_bool(v, path)  -> Option<bool>
jsonext_get_path_float(v, path) -> Option<float>
jsonext_get_path_int(v, path)   -> Option<int>   // integral, in int range
jsonext_get_path_str_or(v, path, fallback: str)   -> str
jsonext_get_path_int_or(v, path, fallback: int)   -> int
jsonext_get_path_bool_or(v, path, fallback: bool) -> bool
```

`None` (or the fallback) when the path does not resolve **or** the value
there has a different JSON kind.

### `jsonext_set_path(v: ref Json, path: str, value: ref Json) -> Option<Json>`

A new value with `value` stored at `path`; the input is not modified.
Missing intermediate containers are created (object, or array when the
next segment is an index); an array index equal to the length appends;
a `null` root/intermediate is treated as "not there yet". The empty
path replaces the root. `None` when the path is malformed, an existing
scalar blocks the way, an object segment meets an array (or the
reverse), or an index skips past the end.

### `jsonext_remove_path(v: ref Json, path: str) -> Option<Json>`

A new value with the entry at `path` removed (object key deleted; array
element removed, later elements shifted down). `None` for a malformed
or empty path (the root cannot be removed) or an unresolved path.

## Merge and patch (`src/merge.xh`)

### `jsonext_merge(a: ref Json, b: ref Json) -> Json`

Deep merge: objects merge key by key, recursing into values that are
objects on both sides; in every other case `b` wins wholesale (arrays
and scalars replace, never concatenate). A `null` in `b` is an ordinary
overwriting value here.

### `jsonext_merge_shallow(a: ref Json, b: ref Json) -> Json`

Top-level object entries of `b` overwrite `a`'s without recursing.
Non-object on either side: `b` wins wholesale.

### `jsonext_merge_patch(target: ref Json, patch: ref Json) -> Json`

RFC 7396 JSON Merge Patch. A non-object patch replaces the target; an
object patch merges key by key and a `null` patch value **deletes**
that key; a non-object target is treated as an empty object.

### `jsonext_diff_keys(a: ref Json, b: ref Json) -> Vec<str>`

Sorted top-level keys whose presence or (deep) value differs between
two objects. Empty when deeply equal, and empty when either side is not
an object (this is a key diff; compare non-objects with `json_equal`).

## Query (`src/query.xh`)

### `jsonext_to_int(v: ref Json) -> Option<int>`

`Some` only for a number with an integral value fitting in `int`.

### `jsonext_is_empty(v: ref Json) -> bool`

True for `null`, `""`, `[]`, `{}`. `0` and `false` are values, not
absence, and are not empty.

### `jsonext_values(v: ref Json) -> Vec<Json>`

Child values in deterministic order: array elements in index order,
object values in sorted-key order. Scalars yield an empty `Vec`.

### `jsonext_keys(v: ref Json) -> Vec<str>`

Sorted object keys; empty `Vec` for non-objects (the
iterate-without-probing form of the stdlib's `json_keys`).

### `jsonext_find_key(v: ref Json, key: str) -> Option<Json>`

First value stored under `key` anywhere in the tree, depth-first with
object keys visited in sorted order (deterministic). `None` when the
key occurs nowhere.

### `jsonext_flatten(v: ref Json) -> Option<Vec<Json>>`

Deeply flattened array leaves in order; nested arrays opened
recursively. `None` when `v` is not an array.

### `jsonext_depth(v: ref Json) -> int`

Scalars 0, empty container 1, each nested container level adds one.

### `jsonext_count_nodes(v: ref Json) -> int`

The value itself plus every descendant.

## Text conveniences (`src/lib.xh`)

### `jsonext_is_valid(text: str) -> bool`

True when `text` is one complete JSON document (trailing junk fails).

### `jsonext_parse_error(text: str) -> Option<str>`

`"byte <position>: <message>"`, or `None` when the text parses. For
diagnostics; programmatic handling should probe `json_parse`'s
`Result<Json, JsonError>`.

### `jsonext_parse_or(text: str, fallback: ref Json) -> Json`

Parse, or yield `fallback` on any error. Never panics on bad input.

### `jsonext_compact(text: str) -> Option<str>`

Parse and re-emit compactly (sorted keys, no spaces). `None` on
invalid input.

### `jsonext_pretty_text(text: str) -> Option<str>`

Parse and re-emit pretty-printed (the stdlib two-space layout). `None`
on invalid input.

### `jsonext_equal_text(a: str, b: str) -> bool`

True only when both texts parse and the values are deep-equal (key
order and whitespace ignored; array order matters).

### `jsonext_stringify_pretty_indent(v: ref Json, width: int) -> str`

Pretty-print with `width` spaces per level (clamped to 0..8; width 0
still breaks lines). Sorted keys, one element per line, empty
containers as `[]` / `{}`. For the standard two-space form prefer the
stdlib `json_stringify_pretty`.

## New in 0.1.1

- `jsonext_get_path_float_or` — see the source comments in `src/lib.xh` for the exact signature and semantics. Requires XPhage 0.1.1.
