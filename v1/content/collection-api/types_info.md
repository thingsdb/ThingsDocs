---
title: "types_info"
weight: 378
---

Returns [Type](../../overview/type) information about all the Types within a collection.

See the [type_info()](../type_info) function documentation for an example of the exposed Type information.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
types_info: || -> (list<mpdata<{
    auto_index: bool,
    created_at: int,
    fields: list<tuple<str, str>>,
    hide_id: bool,
    methods: thing<{
        arguments: list<str>,
        definition: str,
        doc: str,
        with_side_effects: bool
    }>,
    modified_at: int,
    name: str,
    relations: thing<{
        definition: str,
        property: str,
        type: str
    }>,
    type_id: int,
    wrap_only: bool
}>>)
```

### Arguments

None

### Return value

List with Type [mpdata](../../data-types/mpdata) about all Types in the collection.
