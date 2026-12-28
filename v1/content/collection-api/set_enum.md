---
title: "set_enum"
weight: 361
---

Creates a new [enumerator type](../../data-types/enum).

{{% notice note %}}
Since ThingsDB **v1.13.0**, enum names are no longer allowed to start with a lowercase character (`a-z`).
{{% /notice %}}

This function generates a [change](../../overview/changes) and requires a call to [commit()](../commit) if [commit history](../../thingsdb-api/set_history) is enabled for the scope.

### Function

```thingsdb
set_enum: |enum: str, members: (thing | typed)| -> (nil)
```

### Arguments

Argument | Type | Description
-------- | ---- | -----------
enum | str | The name of the [enumerator type](../../data-types/enum) to create.
members | thing | Thing containing all the members to be set _(or enum methods)_.

### Return value

The value `nil`.

### Example

> This code shows how to use ***set_enum()***:

```thingsdb,json_response
set_enum('Status', {
    OK: 0,
    NOK: -1,
    isOk: |this| this == Status{OK},
});
```

> Return value in JSON format

```json
null
```
