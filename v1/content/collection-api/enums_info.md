---
title: "enums_info"
weight: 259
---

Returns [enumeration type](../../data-types/enum) information about all the enum's within a collection scope.

See the [enum_info()](../enum_info) function documentation for an example of the exposed information.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
enums_info: || -> (list<mpdata<{
    created_at: int,
    default: str,
    enum_id: int,
    members: list<[str, any]>,
    methods: thing<{
        arguments: list<str>,
        definition: str,
        doc: str,
        with_side_effects: bool
    }>,
    modified_at: (int | nil),
    name: str
}>>)
```

### Arguments

None

### Return value

List with [mpdata](../../data-types/mpdata) about all enumeration types in the collection scope.
