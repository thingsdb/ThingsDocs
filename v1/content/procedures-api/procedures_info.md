---
title: "procedures_info"
weight: 443
---

Returns procedure information about all procedures in the scope.

See the [procedure_info()](../procedure_info) function documentation for an example of the exposed procedure information.

This function does *not* generate a [change](../../overview/changes).

### Function

```thingsdb
procedures_info: || -> (list<mpdata<{
    arguments: list<str>,
    created_at: int,
    definition: str,
    doc: str,
    name: str,
    with_side_effects: bool
}>>)
```

### Arguments

None

### Return value

List with procedure [mpdata](../../data-types/mpdata)  about all procedures in the scope.
