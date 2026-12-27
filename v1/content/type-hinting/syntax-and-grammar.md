---
title: "Syntax and Grammar"
weight: 238
---

Type hints attach optional type information to closure parameters, return values, and MessagePack/data descriptors.

{{% notice note %}}
Type hints are static annotations only and do **not** affect runtime execution or replace runtime rules such as [Auto-conversion](../../overview/auto-conversion).
{{% /notice %}}

---

## Closures, Parameters, and Return Hints

Closures accept optional per-parameter hints (`:`) and an optional return hint (`->`) before the body:

```text
closure_vars := name (':' hint) ...
ret_hint     := '->' hint_union
closure      := closure_vars '|' (ret_hint)? body
```

{{% notice warning %}}
In the grammar, a closure return hint is always a `hint_union`, so it **must** be wrapped in parentheses—even for a single type (for example, `-> (int)`).
{{% /notice %}}

Examples:

```thingsdb
add = |a: int, b: int| -> (int) {
    a + b;
};

format_id = |id: (int | str)| -> (str) {
    str(id);
};
```

---
## Hint Forms

Both full type hints (`hint`) and payload descriptors (`hint_mp`) share core building blocks, while full `hint` adds collection, async, and wrapper forms.

### Shared Forms (`hint` and `hint_mp`)

* **Named types & literals:** Built-in or custom type names (`str`, `int`, `float`, `bool`, `bytes`, `nil`, `any`, custom types), plus string and integer literals where the grammar permits them.
* **Unions:** Parenthesized `|`-separated alternatives, such as `(int | str)` or `(User | nil)`. Notice that a union must be wrapped in parentheses to nest cleanly inside other hints.
* **Inline thing shapes:** `{prop: hint, opt?: hint}` describes an object-like shape with explicit property hints. Appending `?` to a property name marks that property as optional.
* **Arrays:** `[hint, ...]` (and `hint_mp_arr` in `hint_mp`) describes positional or homogeneous array hints.

### Additional Forms in Full `hint`

* **Typed things (`thing<V>`):** A `thing` whose property/member values conform to `V` (for example, `thing<int>` or `thing<(str | nil)>`), rather than an untyped or arbitrary `thing`.
* **Dictionaries (`dict<K: V>`):** A dictionary mapping keys of type `K` to values of type `V`. In the grammar, `K` is `str`, `int`, `uuid`, or `any`—where `any` here means a mix of those three key types (`str`, `int`, and `uuid`), **not** a literal unrestricted `any` key. `V` can be any hint (`hint`), so value types are not restricted to primitives.
* **Sets (`set<hint>`):** A typed set whose elements match `hint`.
* **Lists (`list<hint>`):** A typed list descriptor whose elements match `hint` (also available in `hint_mp` as `hint_mp_list`).
* **Futures (`future<hint>`):** An asynchronous value that resolves to `hint`.
* **Wraps (`wrap<source: target>`):** Describes a wrapped view or projection from `source` to `target`, where each side is a type name or an inline thing shape.

### Payload Descriptors (`mpdata<hint_mp>`)

`mpdata<hint_mp>` describes MessagePack / serialized payload shapes using the restricted `hint_mp` grammar:

* `list<hint_mp>` and `thing<hint_mp>`
* Unions (`hint_mp_union`), inline thing shapes (`hint_mp_ti`), and arrays (`hint_mp_arr`)
* Type names and string/integer literals

{{% notice note %}}
In `dict<K: V>`, `K` is constrained by the grammar to `any`, `uuid`, `int`, or `str`. Treat `any` in the key position as the union of valid dict key types (`str`, `int`, `uuid`), while `V` accepts the full `hint` grammar.
{{% /notice %}}